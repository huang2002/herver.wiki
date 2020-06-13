# QueryContext

```ts
/**
 * Type of compression options
 */type CompressionOptions = Partial<{
    /**
     * Accepted compression encodings (in preferred order)
     * @defaults ['br', 'gzip', 'deflate']
     */
    compression: string[] | null;
    /**
     * Options for specific encodings
     */
    zlibOptions: ZlibOptions;
    brotliOptions: BrotliOptions;
}>;

/**
 * Class of query context objects
 * (usually created internally)
 */class QueryContext<T extends {} = any> {
    readonly request: IncomingMessage;
    readonly response: ServerResponse;
    store: Partial<T>;

    /**
     * Default compression options
     */
    static compressionDefaults: CompressionOptions;

    /**
     * @param request Native(nodejs provided) request object
     * @param response Native(nodejs provided) response object
     */
    constructor(request: IncomingMessage, response: ServerResponse, store?: Partial<T>);

    /**
     * The requested path (without query string)
     */
    readonly path: string;

    /**
     * The query string (without leading character `?`)
     */
    readonly queryString: string;

    /**
     * Parsed queries
     */
    readonly queries: ReadonlyMap<string, string | string[]>;

    /**
     * Whether the query has been resolved
     * (automatically set to `true` when using built-in responding methods)
     */
    resolved: boolean;

    /**
     * Redirect the query to the given location
     * (default code: 302)
     */
    redirect(location: string, code?: number): void;

    /**
     * End the query with the given HTTP code
     * (with content optionally)
     */
    endWithCode(code: number, content?: string): void;

    /**
     * Create an output stream to pipe response content
     * (this will set `this.resolved` to true)
     */
    createOutput(options?: CompressionOptions): ServerResponse | BrotliCompress;

    /**
     * End the query with the given content
     * (with optional compression options)
     */
    endWithContent(content: string, options?: CompressionOptions): void;

    /**
     * End the query with the file at the given path
     * (with optional compression options; MIME type
     * is automatically detected by the file extension
     * using the `mimeType` map)
     */
    endWithFile(path: string, options?: CompressionOptions): void;
}
```
