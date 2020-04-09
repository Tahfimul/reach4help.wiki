# Redux
We use Redux to maintain and manage our Application State.

We follow the customized version of the `ducks` structure for redux. 
This means that rather than having a separate directory for all action creators and a separate directory for all reducers we divide the Application state into Modules and each Module will be created as a separate directory in [/src/ducks](https://github.com/reach4help/reach4help/tree/master/web-client/src/ducks)

Our Redux Modules, implemented in the ducks structure is further broken up into 3 more parts:
* Actions
* Reducers
* Types

These different parts are discussed in detail below. 
We have implemented middlewares to three together for a more declarative approach to creating actions and reducers.
We have also implemented Utilities that aid in the development process.

## Types
We define `Types` as the name of the Action.
Each Type would have a set of states associated with it.
Currently, there are 2 types of `Types`. Each of these `Types` represents a variation of the approach taken to retrieve data
### Async Type
These are the types in which an action is carried out with the expectation of getting a response only on the invocation of the action.
This can be thought of as the regular `request` and `response` model where you get the response only whenever a request is made.
This `Type` can be used for actions such as
* Making an API call using Axios, Fetch, XMLHttpRequest
* Client SDK of a particular service that returns a promise that resolves with data when invoked
* Executing Firebase Queries for fetching data once (not listening for updates as that would be multiple responses for a request)

This `Type` has the following states
* PENDING - When an action has been invoked but hasn't been fulfilled yet
* COMPLETED - When an Action has been carried out and the response has been obtained for the Action
* REJECTED - When an Action didn't succeed and failed with an error
### Observer Type
These are the types in which an action is carried out with the expectation of getting more than one response at different time intervals.
This can be thought of as the `Subscription` Model where the client subscribes for updates and receives updates whenever they are available from the server.
This `Type` can be used for actions such as
* Implementing listeners to snapshot updates from firestore
* Implementing listeners for auth state change in firebase auth
* Implementing listeners for WebSockets
* Implementing listeners for 3rd party services using their SDK

This `Type` has the following states
* SUBSCRIBE - When an action to subscribe to service has been invoked
* UNSUBSCRIBE - When an action to unsubscribe from service has been invoked
* UPDATED - Whenever a response has been obtained from the service
* ERROR - Whenever an error occurs during the subscription or processing of data obtained in response from a subscription

An Example `Type` can be found at [/src/ducks/auth/types.js](https://github.com/reach4help/reach4help/blob/master/web-client/src/ducks/auth/types.ts)
## Actions
We define Actions as the bundle of the various implementation of the action, the Type Group, and the payload that is to be given to the implementations whenever the action is to be carried out.
 
The Actions should be created at [/src/ducks](https://github.com/reach4help/reach4help/tree/master/web-client/src/ducks)/<module_name>/actions.ts

You must only declare the Actions inside of these