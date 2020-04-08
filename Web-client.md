# Components

## Container components 

Location: [src/containers](https://github.com/reach4help/reach4help/tree/master/web-client/src/containers)

Usually referred to as just **containers**, these components' main responsibility is to manage logic. 
They act as a bridge between the **redux store** and **presentational components**.

**Do's:**
* Interact with redux;
* Handle redirects;
* Have complex logic with react component lifecycle;
* Decide what components to render;

**Dont's:**
* Declare CSS or any other presentational related aspect;
* Have business logic (should be abstracted to managers as much as possible);

## Presentational Components

Location: [src/components](https://github.com/reach4help/reach4help/tree/master/web-client/src/components)

Usually referred to as just **components**, Presentational Components are dummy components that should be as atomic as possible and should only worry about the presentation layer.

**Do's:**
* Received props and render output;
* Have presentational state (ex: toggle state);
* Define styles;
* Receive callbacks by props, to abstract logic.

**Dont's:**
* Communicate with redux;
* Be broad (they should be as modular as possible);
* Have logic that is not presentational (ex: Should **not** be the ones to process a form or to validate it)


# Pages & Routes

**Pages** and **routes** are the bridge navigation and containers/components. 

## Pages

Location: [src/pages](https://github.com/reach4help/reach4help/tree/master/web-client/src/components)

Pages are responsible for defining and managing the available routes. 

These are some of the examples of responsibilities that pages might have:

1. [MasterPage](https://github.com/reach4help/reach4help/blob/master/web-client/src/pages/MasterPage.tsx), is responsible for instantiating the router and main routes/pages.
2. [AuthenticatedPage](https://github.com/reach4help/reach4help/blob/master/web-client/src/pages/AuthenticatedPage.tsx), is responsible for deciding whether or not to render routes that should **only be visible** when the user is authenticated.





