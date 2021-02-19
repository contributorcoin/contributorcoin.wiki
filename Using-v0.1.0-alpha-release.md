The [v0.1.0-alpha pre-release](https://github.com/contributorcoin/contributorcoin/releases/tag/v0.1.0-alpha) uses basic blockchain functionality to outline the premise of Contributorcoin. Please see below for usage instructions!

## API and Commands

This version is created for a local development environment and is not ready for production. By running `yarn dev` a HTTP port is opened at `:3001` and a P2P port is opened at `:5001`. Please see below to learn more about nodes and ports. You can make API calls through a service like [Postman](https://www.postman.com/), mimicking the blockchain functionality with the below commands:

- `GET /blocks`: retrieves the current blockchain
- `POST /create`: creates a new block from existing transactions (this is only used for testing purposes and should be removed or better protected later)
- `GET /transactions`: retrieves all transactions in the transaction pool
- `POST /transact`: creates a new transaction (either a standard transaction or a stake)
- `POST /contribute`: creates a new contribution transaction (this is the core element of Contributorcoin, needs a lot of work for validation, etc.)
- `GET /public-key`: retrieves the public key for the current wallet
- `GET /balance`: retrieves the balance of the current wallet
- `GET /balance/:publicKey`: retrieves the account balance of an account based on the public key

## Extra nodes
You can also setup extra nodes by adding environment variables in a new terminal window

#### Environment variables

- `HTTP_PORT`: defaults to `:3001` and can be set to any other for additional nodes
- `P2P_PORT`: defaults to `:5001` and can be set to any other for additional nodes
- `PEERS`: defaults to an empty array [] and you can add a comma-separated string of other nodes (eg. ws://localhost:3001 to connect to the original default node)