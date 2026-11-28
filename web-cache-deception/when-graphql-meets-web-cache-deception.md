# When GraphQL Meets Web Cache Deception

Hello, I’m **0x_karim** from Morocco, passionate about cybersecurity, particularly discovering vulnerabilities in websites and web applications. I enjoy analyzing systems, identifying security weaknesses, and finding ways to improve their security.

Today, I’d like to share an interesting vulnerability I came across during a recent security assessment.

---

## The Challenge Behind Web Cache Deception

Web Cache Deception vulnerabilities can be particularly tricky to discover, especially when dealing with applications built around GraphQL.

At first glance, finding a way to exploit this behavior might seem unlikely. But with a little creativity and a few interesting techniques, I managed to make it work and successfully identify a Web Cache Deception vulnerability in a GraphQL-based application.

Let’s take a closer look at how I did it.

---

## Finding a Way to Exploit GraphQL

While testing the application, I decided to investigate the API subdomain and identify the endpoint responsible for retrieving users’ personal information.

After some reconnaissance, I discovered that the application was using GraphQL, with requests handled through the `POST` method.

The initial request looked something like this:

```http
POST /api/graphql HTTP/2
Host: target.com
Content-Type: application/json

{
  "query": "..."
}
```

I started experimenting with several GraphQL-related techniques, hoping to find an interesting attack vector. However, none of them produced useful results.

Then, I decided to try something different: What if I converted the `POST` request into a `GET` request?

To my surprise, it worked!

The server processed the request successfully, returning the user’s personal information in the response.

While inspecting the response headers, one particular header caught my attention:

```http
CF-Cache-Status: DYNAMIC
```

This made me curious. Could I somehow turn this behavior into a Web Cache Deception vulnerability?

My first attempt was to append a static file extension to the endpoint:

```text
/api/graphql/test.css?query=
```

Unfortunately, this didn’t work.

After experimenting with different URL structures, I finally found a variation that worked:

```text
/api/graphql;test.css?query=
```

To confirm the behavior, I sent the request again and inspected the response headers.

This time, Cloudflare returned:

```http
CF-Cache-Status: HIT
```

The response was served from Cloudflare’s cache.

---

## Why It Matters

Caching user-specific responses can introduce serious security risks when the cache does not properly distinguish between authenticated users and shared requests.

Depending on the caching behavior and cache key configuration, sensitive information could potentially be served to unauthorized users.

This highlights the importance of carefully handling caching rules for dynamic API endpoints, especially those returning user-specific data.
