---
name: api-client
description: Front-end API layer — an axios wrapper class, an app client that unwraps the API's response envelope, and typed endpoint functions per domain. Use when adding or changing an endpoint function, the HTTP client, or a client for a third-party API.
---

# API client

## The layers

```
component → react-query hook → endpoint function → ApiHttpClient → HttpClient → axios
            useGetCategory     fetchCategory        unwraps envelope  object args
```

Each layer only talks to the one below it. Components never import endpoint functions or a client; they go through a react-query hook.

## HttpClient

`lib/api/http-client.ts` is a thin class around one axios instance. It takes object args and returns `res.data`, so callers never see the axios response:

```ts
export type RequestArgs = { url: string; config?: AxiosRequestConfig };
export type PayloadRequestArgs<Payload> = RequestArgs & { payload: Payload };

export class HttpClient {
  private instance: AxiosInstance;

  constructor(baseURL?: string) {
    this.instance = axios.create({ baseURL, headers: { "Content-Type": "application/json" } });
  }

  async get<Response>({ url, config }: RequestArgs) {
    const res = await this.instance.get<Response>(url, config);
    return res.data;
  }

  async post<Response = undefined, Payload = unknown>({
    url,
    payload,
    config,
  }: PayloadRequestArgs<Payload>) {
    const res = await this.instance.post<Response, AxiosResponse<Response, Payload>, Payload>(
      url,
      payload,
      config
    );
    return res.data;
  }

  async put<Response = undefined, Payload = unknown>({
    url,
    payload,
    config,
  }: PayloadRequestArgs<Payload>) {
    const res = await this.instance.put<Response, AxiosResponse<Response, Payload>, Payload>(
      url,
      payload,
      config
    );
    return res.data;
  }

  async patch<Response = undefined, Payload = unknown>({
    url,
    payload,
    config,
  }: PayloadRequestArgs<Payload>) {
    const res = await this.instance.patch<Response, AxiosResponse<Response, Payload>, Payload>(
      url,
      payload,
      config
    );
    return res.data;
  }

  async delete<Response = undefined>({ url, config }: RequestArgs) {
    const res = await this.instance.delete<Response>(url, config);
    return res.data;
  }
}
```

- One method per HTTP verb, each generic on `Response` (and `Payload` for a body), so endpoint functions are typed without casts.
- `Response` defaults to `undefined` for writes, so an endpoint that returns nothing needs no generic.
- `put` replaces the whole resource and `patch` changes only the fields sent. Pick the one the API implements.
- Use `config` for per-request headers or params, such as `Authorization` for a third-party token.

## ApiHttpClient

Your own API wraps every response in an envelope:

```ts
type ApiResponse<T> =
  | { status: number; success: true; data: T }
  | { status: number; success: false; error: string };
```

`ApiHttpClient` extends `HttpClient` with the API's base URL and unwraps it. It returns `data`, or throws `new Error(error)`:

```ts
export class ApiHttpClient extends HttpClient {
  constructor() {
    super("/api");
  }

  private apiResponseHandler<T>(res: ApiResponse<T>) {
    if (!res.success) throw new Error(res.error);
    return res.data;
  }

  async get<Response>({ url, config }: RequestArgs) {
    const res = await super.get<ApiResponse<Response>>({ url, config });
    return this.apiResponseHandler(res);
  }

  async post<Response = undefined, Payload = unknown>(args: PayloadRequestArgs<Payload>) {
    const res = await super.post<ApiResponse<Response>, Payload>(args);
    return this.apiResponseHandler(res);
  }

  async put<Response = undefined, Payload = unknown>(args: PayloadRequestArgs<Payload>) {
    const res = await super.put<ApiResponse<Response>, Payload>(args);
    return this.apiResponseHandler(res);
  }

  async patch<Response = undefined, Payload = unknown>(args: PayloadRequestArgs<Payload>) {
    const res = await super.patch<ApiResponse<Response>, Payload>(args);
    return this.apiResponseHandler(res);
  }

  async delete<Response = undefined>(args: RequestArgs) {
    const res = await super.delete<ApiResponse<Response>>(args);
    return this.apiResponseHandler(res);
  }
}

export const apiHttpClient = new ApiHttpClient();
```

- Hooks and components only ever see `data`, or an `Error` whose message is the API's. They never check `success`.
- Export one shared instance, not the class, for callers.

## Endpoint functions

`api/endpoints/client/<domain>.ts`, one file per domain:

```ts
export const fetchCategories = async () =>
  await apiHttpClient.get<Category[]>({ url: "/categories" });

export const fetchCategory = async (id: Category["id"]) =>
  await apiHttpClient.get<Category>({ url: `/categories/${id}` });

export const createCategory = async (payload: Pick<Category, "name">) =>
  await apiHttpClient.post<Category>({ url: "/categories", payload });

// put: the whole resource
export const updateCategory = async ({
  id,
  payload,
}: {
  id: Category["id"];
  payload: Pick<Category, "name">;
}) => await apiHttpClient.put<Category>({ url: `/categories/${id}`, payload });

// patch: only the fields sent
export const updateTransaction = async ({
  id,
  payload,
}: {
  id: Transaction["id"];
  payload: Partial<Pick<Transaction, "categoryId" | "notes">>;
}) => await apiHttpClient.patch<Transaction>({ url: `/transactions/${id}`, payload });

export const deleteCategory = async (id: Category["id"]) =>
  await apiHttpClient.delete<Pick<Category, "id">>({ url: `/categories/${id}` });
```

- Name them with these verbs: `fetch`, `create`, `update`, `delete`, `bulkUpdate`.
- Pass one argument as is. Put two or more in one object: path params by name (`id`), the body as `payload`.
- Type the response through the client's generic. Derive argument types from the entity (`Category["id"]`, `Pick<Category, "name">`), not new ad-hoc types.
- A list that takes filters, sort and pages is a `POST` with the query as its payload, so the query object isn't squeezed into a URL.
- Arrow functions, with no explicit return types.

## Third-party APIs

These are called from the server, never the browser, and live in `api/endpoints/server/<service>/`:

```
monzo/
  monzo-http-client.ts   export const monzoHttpClient = new HttpClient(process.env.MONZO_API_URL);
  monzo-api-error.ts     class MonzoApiError extends Error { status; error }
  transactions.ts        fetchMonzoTransactions({ accessToken, accountId, since })
  index.ts
```

- Give each service its own `HttpClient` instance with its base URL.
- Catch `AxiosError` in the endpoint function and rethrow it as `<Service>ApiError`, carrying the upstream `status` and error body, so callers don't depend on axios.
