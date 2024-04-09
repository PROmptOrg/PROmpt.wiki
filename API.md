# Paths and examples

## Configure kong
* Run `make start`
* Wait until all services start
* Run `make kong-configure`

## Signup-service
* to sign up:`kong:8000/services/signup/api/signup`
```json
{
  "username": "username",
  "email": "email@example.com",
  "password": "password"
}
```
## Chat-creator
* manage chats: `kong:8000/services/chat-creator/api/chats`
```json
{
  "chatname": "chatname"
}
```
* manage chat members: `kong:8000/services/chat-creator/api/chats/members`
```json
{
  "user_id": 1,
  "chat_id": 1
}
```
## Messages producer
* send text messages: `kong:8000/message-producer/api/messages/text?message=message`
message format:
```json
{
  "chat_id": 1,
  "sender_id": 1,
  "content": "content"
}
```
