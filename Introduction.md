# Telega Introduction

## Why do you need functional DTOs

### The Billion Dollar Mistake

Suppose you have a type `UserFull` wich has the following properties:

```C#
bool Blocked;
bool PhoneCallsAvailable;
bool PhoneCallsPrivate;
bool CanPinMessage;
User User;
string About;
Contacts.Link Link;
Photo ProfilePhoto;
PeerNotifySettings NotifySettings;
BotInfo BotInfo;
int? PinnedMsgId;
int CommonChatsCount;
```

How do you know which fields are optional? For example `User` is class, so the property in nullable, but in fact it is always presented. In contrast with the last property `BotInfo` can be nullable. It brings a lot of mess. It is called The Billion Dollar Mistake. How can we avoid it? Here comes [LanguageExt](https://github.com/louthy/language-ext). Here is the code from Telega which uses `Option` type:

```C#
bool Blocked;
bool PhoneCallsAvailable;
bool PhoneCallsPrivate;
bool CanPinMessage;
User User;
Option<string> About;
Contacts.Link Link;
Option<Photo> ProfilePhoto;
PeerNotifySettings NotifySettings;
Option<BotInfo> BotInfo;
Option<int> PinnedMsgId;
int CommonChatsCount;
```

`Option<T>` has two states: `None` and `Some<T>`. It is a struct so it can not be `null`. `Some<T>` can not have `null` value, so `Some(null)` is restricted, but `Some('some string')` or `Some('')` is allowed.

Ok, great, but `User` still can be `null` right? Why don't we mark it as `Some<User>`? Of course we can, but it will be very inconvenient to use it. I mean, you'll need to write `userFull.User.Value` instead of just `userFull.User` in many cases. Because of that Telega introduces convention that there is no `null` values even in nullable types. The constructor checks the argument and throws `ArgumentNullException` if `null` is passed.

Ok, DTOs of Telega can not have null values, a constructor checks that arguments are not `null`. But can I create a DTO and assign `null` to some nullable property of DTO later? No, read the next section.

### Immutability

Immutability is not new, but it gained popularity recently. The idea is that you can not change an object after it is created. All Telega DTO properties are `public readonly`. Instead of usual arrays which are mutable and nullable a struct `Arr<T>` of LanguageExt is used. But byte arrays are an exception. There is a special structure called `Bytes`. You can extract `byte[]` from it with method `.ToArray()`, which creates a copy of the original array to prevent any changes.

So should you create DTOs from the scratch each time? No, you have `.With` method, which takes existing DTO and create a new one with changes you need. For example, you want to send message and you created a DTO of type `SendMessage`. It has a bunch of properties:

```C#
bool NoWebpage;
bool Silent;
bool Background;
bool ClearDraft;
InputPeer Peer;
Option<int> ReplyToMsgId;
string Message;
long RandomId;
Option<T.ReplyMarkup> ReplyMarkup;
Option<Arr<T.MessageEntity>> Entities;
```

But often you need to change only `Peer` and `Message` (lets ignore `RandomId`). So you can create a DTO which will have all these unneeded properties, lets call it `sendMessageBase`. Then you can use it like

```C#
await tg.Call(sendMessageBase.With(message: "some message", peer: new InputPeer.SelfTag()))
```

__Important note__: `Arr<T>` can hold null values, so the 'right' decision is usage of `Arr<Some<T>>`, but it will bloat a code too much.

### Disjoint unions

There is a problem with inheritance in OOP. Suppose you have `InputUserType` empty abstract class. It has the following children: `InputUserEmpty`, `InputUserSelf`, `InputUser`:

```C#
abstract class InputUserType { }

class InputUserEmpty : InputUserType
{
    public InputUserEmpty() { }
}

class InputUserSelf : InputUserType
{
    public InputUserSelf() { }
}

class InputUser : InputUserType
{
    public readonly int UserId;
    public readonly long AccessHash;

    public InputUser(
        int userId,
        long accessHash
    ) {
        UserId = userId;
        AccessHash = accessHash;
    }
}
```

The first problem is that anyone can inherit from `InputUserType`, not just the library types. The second problem is that you can not easily see all derived classes of a type. The third problem is that you can not force yourself to handle all derived classes, you can use `if (type is InputUserSelf x) { } else if (type is ...` or make `switch`, but result is the same. There are other problems as well, but lets focus on listed. So how can we solve them?

Disjoint unions can help us, let me explain it by refactoring the example. First of all, lets put all derived classes into one and remove inheritance:

```C#
class InputUserType
{
    public class InputUserEmpty
    {
        public InputUserEmpty() { }
    }

    public class InputUserSelf
    {
        public InputUserSelf() { }
    }

    public class InputUser
    {
        public readonly int UserId;
        public readonly long AccessHash;

        public InputUser(
            int userId,
            long accessHash
        ) {
            UserId = userId;
            AccessHash = accessHash;
        }
    }
}
```

The first and the second problems will be solved. Lets enhance naming:

```C#
class InputUser
{
    public class EmptyTag
    {
        public EmptyTag() { }
    }

    public class SelfTag
    {
        public SelfTag() { }
    }

    public class Tag
    {
        public readonly int UserId;
        public readonly long AccessHash;

        public Tag(
            int userId,
            long accessHash
        ) {
            UserId = userId;
            AccessHash = accessHash;
        }
    }
}
```

`InputUser` is used like namespace right now, it is just a container for children. Here is a magic part. Try to look at the code and figure out what is happening, the explanation is below the code.

```C#
class InputUser
{
    public class EmptyTag { ... }
    public class SelfTag { ...  }
    public class Tag { ... }

    readonly object _tag;
    InputUser(object tag) => _tag = tag;

    public static implicit operator InputUser(EmptyTag tag) => new InputUser(tag);
    public static implicit operator InputUser(SelfTag tag) => new InputUser(tag);
    public static implicit operator InputUser(Tag tag) => new InputUser(tag);
}
```

Now you can not create `InputUser` by yourself because the constructor is private. You need to create `EmptyTag`, `SelfTag` or `Tag` first and cast it to `InputUser` then. It looks like `(InputUser) new InputUser.EmptyTag()`, but `(InputUser)` part can be omitted quite often. A `Tag` is stored in the private field and can not be accessed easily.

So how do we work with it? Why do we need such complexity? Wait a bit, we're almost there. Lets solve the 3 problem. Lets introduce the method, that takes functions, that take some `Tag` and returns some `T`. It sounds scary, but the signature is simple

```C#
T Match<T>(
    Func<EmptyTag, T> emptyTag,
    Func<SelfTag, T> selfTag,
    Func<Tag, T> tag
);
```

How can it help us? I will switch to another example to make it obvious. There is a `FileType`, which has the following method

```C#
public T Match<T>(
    Func<UnknownTag, T> unknownTag,
    Func<PartialTag, T> partialTag,
    Func<JpegTag, T> jpegTag,
    Func<GifTag, T> gifTag,
    Func<PngTag, T> pngTag,
    Func<PdfTag, T> pdfTag,
    Func<Mp3Tag, T> mp3Tag,
    Func<MovTag, T> movTag,
    Func<Mp4Tag, T> mp4Tag,
    Func<WebpTag, T> webpTag
)
```

Suppose you need to get a file extension. Then `Match` method shines:

```C#
var fileTypeExt = fileType.Match(
    pngTag: _ => ".png",
    jpegTag: _ => ".jpeg",
    ...
);
```

This method forces you to handle all cases, you will not skip any. But what if you do not need to handle all cases, just one or two cases? Then you need another method, which allows it, but forces you to handle all cases in a different way:

```C#
public T Match<T>(
    Func<T> _,
    Func<UnknownTag, T> unknownTag = null,
    Func<PartialTag, T> partialTag = null,
    Func<JpegTag, T> jpegTag = null,
    Func<GifTag, T> gifTag = null,
    Func<PngTag, T> pngTag = null,
    Func<PdfTag, T> pdfTag = null,
    Func<Mp3Tag, T> mp3Tag = null,
    Func<MovTag, T> movTag = null,
    Func<Mp4Tag, T> mp4Tag = null,
    Func<WebpTag, T> webpTag = null
);
```

You can use it like:

```C#
var fileTypeExt = fileType.Match(
    pngTag: _ => ".png",
    jpegTag: _ => ".jpeg",
    _: () => throw new NotImplementedException()
);
```

`_` function signature is `Func<string>` as others, but it never returns because of exception.

So we have built a disjoint union! But let me show you how it simplifies real tasks.

Lets take an example of `Chat` type, it has `EmptyTag`, `Tag`, `ForbiddenTag`, `ChannelTag`, `ChannelForbiddenTag`. Suppose you need only channels, you want to skip private conversations, forbidden chats. How can you make it with a new `Match` method?

```C#
IEnumerable<Chat> chats = ...; // Suppose you have some chats
IEnumerable<Chat.ChannelTag> channels = chats.Chats.Choose(x => x.Match(channelTag: Some, _: () => None));
```

How does it work? `Some` is a function of `LanguageExt.Prelude` which return `Some<T>` of `Option<T>`, `None` is a variable for `None` state of `Option<T>`. `Choose` method takes element `x` of a sequence, apply some function that returns `Option<T>` to it and then filters the sequence leaving only `Some<T>` elements. Do you feel the power of functional programming now?

Lets simplify it further. You would not copypaste

```C#
.Match(xyzTag: Some, _: () => None)
```

over and over. Lets use a function `Option<Chat.ChannelTag> AsChannelTag()`, which tries to cast `Chat` to `ChannelTag` as the previous excerpt. Then we can rewrite the code as

```C#
var channels = chats.Chats.Choose(x => x.AsChannelTag());
```

For those who love a functional approach, there is a syntax

```C#
var channels = chats.Chats.Choose(Chat.AsChannelTag);
```

## Introduction TODOs

* add examples of `Option` and `Arr` usage
* describe `TelegramClient`
