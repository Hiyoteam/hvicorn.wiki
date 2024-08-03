# TL;DR
Events is a series of Pydantic models used in Hvicorn to represent packets from/to Hack.Chat.

# Why Hvicorn use Models?
Pydantic's Models give us better type-checking, while encountering a deterministic structure rather than raw JSON when developers interact with events.

# Currently available Models?
## Request-Side
In v0.1.1, the currently available Request-Side Models are: 
- ChangeColorRequest
- ChangeNickRequest
- ChatRequest
- EmoteRequest
- InviteRequest
- JoinRequest
- UpdateMessageRequest
- WhisperRequest
- CustomRequest
- PingRequest

## Response-Side
In v0.1.1, the currently available Response-Side Models are: 
- CaptchaPackage
- ChangeNickPackage
- ChatPackage
- EmotePackage
- InfoPackage
- InvitePackage
- LockroomPackage
- OnlineAddPackage
- OnlineRemovePackage
- OnlineSetPackage
- UpdateMessagePackage
- UpdateUserPackage
- WarnPackage
- WhisperSentPackage
- WhisperPackage
- RateLimitedPackage
- UncatchedPackage