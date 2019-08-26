Api sever is designed as bridge between substrate blockchain and app/device. The server framework is juniper based on hyper.

Hyper is a fast, safe HTTP implementation written in and for Rust.Hyper implement all request/response via "async IO" (non-blocking sockets) via the Tokio and Futures crates. 
Juniper is GraphQL query implementation in Rust, provide most efficient and most flexible query service.

For the interface to substrate part, most of code from substrate code base. Functionalists include get metadata, query storage, send transaction and subscription.

# api implemented.
## query user info via user id.

[[images/query_user.png]]

## query identity via id.

[[images/query_identity.png]]

## query token via id.

[[images/query_token.png]]

## list all identity belongs to an address

[[images/owned_identity.png]]

## list all tokens belongs to an address

[[images/owned_token.png]]

## query token's details

[[images/token_info.png]]