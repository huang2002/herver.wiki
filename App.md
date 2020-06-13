# App

```ts
/**
 * Type of `next` callbacks
 */type NextCallback = () => Promise<void>;

/**
 * Type of query handlers
 * @param context A query context object used to deal with the query
 * @param next A callback which returns a promise resolved after all
 * trailing handlers are finished
 */type QueryHandler = (context: QueryContext, next: NextCallback) => Promise<void>;

/**
 * Type of app options (see corresponding properties in `App` for details)
 */type AppOptions = Partial<{
    handlers: QueryHandler[];
    defaultCode: number;
}>;

/**
 * Class of server apps
 * @event error Emits when an error occurs
 */class App extends EventEmitter implements Required<AppOptions> {

    constructor(options?: AppOptions);

    /**
     * Query handlers (can be added using the `use` method)
     */
    handlers: QueryHandler[];

    /**
     * Default status code
     * @default 404
     */
    defaultCode: number;

    /**
     * Unique request listener
     */
    readonly listener: (request: IncomingMessage, response: ServerResponse) => void;

    /**
     * Start a server at the given port and returns it
     * @returns The server instance created
     */
    listen(port: number, listeningListener?: () => void): Server;

    /**
     * Add the given handler to the app
     */
    use(handler: QueryHandler): this;

    /**
     * Remove the given handler from the app
     */
    disuse(handler: QueryHandler): this;
}
```
