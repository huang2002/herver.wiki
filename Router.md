# Router

```ts
/**
 * Type of route descriptions
 */type RouteDescription = string | RegExp;

/**
 * Type of route objects
 */interface Route {
    /**
     * Accepted HTTP methods
     */
    methods: string[];
    /**
     * The route description
     */
    description: RouteDescription;
    /**
     * The handler of the route
     */
    handler: QueryHandler;
}

/**
 * The class of routers
 */class Router {

    /**
     * The key used to store routing result
     */
    storeKey: string;

    /**
     * Route objects (can be added using the utility methods)
     */
    routes: Route[];

    /**
     * The unique hander of the router
     * (use this in your app to make the router work)
     */
    readonly handler: QueryHandler;

    /**
     * Add a route
     */
    addRoute(methods: string[], description: RouteDescription, handler: QueryHandler): this;

    /**
     * Utility methods similar to `addRoute`,
     * which add routes of specific HTTP methods
     * determined by their names
     */
    get(description: RouteDescription, handler: QueryHandler): this;
    post(description: RouteDescription, handler: QueryHandler): this;
    put(description: RouteDescription, handler: QueryHandler): this;
    patch(description: RouteDescription, handler: QueryHandler): this;
    delete(description: RouteDescription, handler: QueryHandler): this;
    head(description: RouteDescription, handler: QueryHandler): this;
}
```
