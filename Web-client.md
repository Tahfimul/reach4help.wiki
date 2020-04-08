# Containers & Components

## Container components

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


