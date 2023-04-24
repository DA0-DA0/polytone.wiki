Every note has a pair, which corresponds to the voice module that the note is connected to. This can either be set [during instantiation](https://github.com/DA0-DA0/polytone/blob/053d016276e88af816947f68b0efc9d3cce126bf/contracts/note/src/msg.rs#L8-L13), or note modules will pair with [the first voice module](https://github.com/DA0-DA0/polytone/blob/053d016276e88af816947f68b0efc9d3cce126bf/contracts/note/src/ibc.rs#L53-L59) they are connected to. Once paired, a note [will reject](https://github.com/DA0-DA0/polytone/blob/053d016276e88af816947f68b0efc9d3cce126bf/contracts/note/src/ibc.rs#L32-L37) all future connections to a different voice module.

![image](https://user-images.githubusercontent.com/30676292/234088866-91fd24e8-8081-4e5d-ab2d-6ea157e1b430.png)

This means that if a channel closes between a note and its pair, anyone can re-open the channel permissionlessly and re-enable the accounts. While a note has a pair but no channel, those accounts are paused as the note [will not send](https://github.com/DA0-DA0/polytone/blob/053d016276e88af816947f68b0efc9d3cce126bf/contracts/note/src/contract.rs#L118) any messages to control them.

To ensure that the same account will be used, even if a channel closes, the voice module [generates user account addresses](https://github.com/DA0-DA0/polytone/blob/053d016276e88af816947f68b0efc9d3cce126bf/contracts/voice/src/contract.rs#L141-L158) based on the `(connection_id, note_port, user_address)` triplet. This ensures that two notes on the same remote chain will have different addresses for a user, but a channel closing and being reopened (channel ID changes) won't cause the user's account to change.

## Connections

The above handles channel closure, there are two remaining cases:

1. Light [client missbehavior](https://github.com/cosmos/ibc-go/blob/main/e2e/tests/core/client_test.go#L223) freezes a light client.
2. Light [client expiry](https://github.com/0xekez/cw-ibc-example/blob/main/tests/strangelove/light_client_expiry_test.go) freezes a light client.

In both cases the behavior is the same: no packets (including timeouts) will be sendable on the connection until it is recovered by x/gov. Once x/gov restores the channel, pending timeouts will be delivered and the state machine will advance. In this sense, we can treat issues at the light client level like a pause, and don't need additional handling in Polytone.