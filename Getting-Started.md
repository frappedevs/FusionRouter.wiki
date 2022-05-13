Before getting started, ask yourself the questions below to see if you really need FusionRouter in your project. FusionRouter is a solution designed for complex UI projects. If what you are building does not have a complex page structure, there is really no point using FusionRouter as wrapping your page into a state should be enough already.

1. Does your UI contain a complex and huge page structure that contains nested pages? (e.g. Pages in pages)
2. Does your UI require some sort of implicitly-defined navigation? (things like, going back, going forward, etc)

Of course, you can still use FusionRouter even if you do not agree with any of the questions above, but it's noted that existing solutions that are more simple to work with, should be able to satisfy your developmental needs. Using FusionRouter is easy for sure, but you would have to adopt a more complex project structure for your UI (Vue/React/Svelte-like, etc), not ideal if you are just making something really simple as you will waste a lot more time on getting used to the new project structure FusionRouter suggests.

With that all being said, let's begin.

## Common project structure
FusionRouter will work in any project structure as it was never designed for a specific structure only, but for better maintainability, we personally recommend having your UI done in an app-like structure, like this:

```
AppFolder: Folder
  -> App.lua: ModuleScript -- Creates the base application and load needed modules
  -> Router.lua: ModuleScript -- Creates the router for this application
  -> Pages: Folder -- Holds page functions wrapped in ModuleScripts
  -> Layouts: Folder? -- Optional, holds functions that render the app UI layout, all wrapped in ModuleScripts
  -> Components: Folder? -- Optional, holds functions that create app-specific components, all wrapped in ModuleScripts
```

Developers who have previously worked on web applications, you might find this extremely similar. This is because FusionRouter is heavily influenced by Vue and Vue Router. A lot of features in FusionRouter are from Vue Router actually.

## The syntax
There's not a lot to learn in FusionRouter, you just need to get the hang of how to define routes and push to a route. FusionRouter is typed and the types for each method should be able to explain 90% of everything. We still want to cover this section because not everyone would prefer reading source code, just to learn the syntax.

***
### Exported Types
#### `Route<T>`
```lua
Route<T>: {
    Path: T,
    Page: ({ Router: Router, [any]: any }) -> (Instance),
    Data: { [string]: any }
}
```
The type definition for a route entry. The `Path` field should be a string, but optional if a `string` index is provided in `Routes`. The `Page` function is how you provide the page to the route. The `Data` table will get automatically converted into states, each route should share have the same table members in the `Data` field.

Example:
```lua
{
   Path = "/error/",
   Page = function(props) return New "Frame" {} end,
   Data = { Title = "Error" }
}
```

#### `Routes`
```lua
Routes<: {
    [string | number]: Route<string?>
}
```
The type definition for a table of routes. When the index is a `string`, `Route.Path` would be based on the index.

***
### Methods
#### `Router:push()`
```lua
push: (Router, string, parameters: { [any]: any }) -> ()
```
Pushes a new route to the history stack, all active RouterView will be updated with the new pushed route.

#### `Router:back()`
```lua
back: (Router, number?) -> ()
```
Go back to the previous page. If a `number` is specified, it would go back to the last `x` page(s), where x is the `number`. If the router was not able to go back, will error. Use `Router:canGoBack()` to prevent unwanted errors.

#### `Router:canGoBack()`
```lua
canGoBack: (Router, number?) -> ()
```
Checks if router is able to go back to the previous page. Like `Router:back()`, if a `number` is specified, it would check if router is able go back to the last `x` page(s).

#### `Router:getRouterView()`
```lua
getRouterView: (Router, (string) -> ()) -> (Instance)
```
Creates a new RouterView frame and returns it. If a `function` is provided, it would call the function for lifecycle events, useful for implementing page transitions.

#### `Router:addRoute()`
```lua
addRoute: (Router, Route<string>) -> ()
```
Adds a new route to Router.

#### `Router:checkRoute()`
```lua
checkRoute: (Router, string) -> (boolean)
```
Checks if the path is FusionRouter-compilant

#### `Router:setRoute()`
```lua
setRoute: (Router, Route<string>, { [any]: any }) -> ()
```
Should not be used normally, sets the router to a specific route.

***
### Constructor
```lua
Router: (Routes<string?>) -> (Router)
```
Creates a new router with the specified routes. If the index of the route is a string, FusionRouter will automatically assume it's the path of the route. Otherwise it would read `Route.Path: string?`.
