# createStaticHandler

```ts
/**
 * The type of static handler options
 */type StaticHandlerOptions = Partial<{
    /**
     * Default page pathes
     * @defaults ['index.html']
     */
    defaultPages: string[] | null;
    /**
     * Accepted HTTP methods
     * @defaults ['GET', 'HEAD']
     */
    methods: string[];
    /**
     * Whether to end the request with 404
     * if no matched pages are found
     * @default false
     */
    terminal: boolean;
}>;

/**
 * Create a handler for static files
 */const createStaticHandler: {
    (root?: string, options?: Partial<{
        /**
         * Default page pathes
         * @defaults ['index.html']
         */
        defaultPages: string[] | null;
        /**
         * Accepted HTTP methods
         * @defaults ['GET', 'HEAD']
         */
        methods: string[];
        /**
         * Whether to end the request with 404
         * if no matched pages are found
         * @default false
         */
        terminal: boolean;
    }> | undefined): QueryHandler;

    /**
     * Default options for `createStaticHandler`
     */
    defaults: Required<Partial<{
        /**
         * Default page pathes
         * @defaults ['index.html']
         */
        defaultPages: string[] | null;
        /**
         * Accepted HTTP methods
         * @defaults ['GET', 'HEAD']
         */
        methods: string[];
        /**
         * Whether to end the request with 404
         * if no matched pages are found
         * @default false
         */
        terminal: boolean;
    }>>;
};
```
