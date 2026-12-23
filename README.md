# Henry Méndez

Software engineer based in Mexico. I build web apps with Ruby on Rails and React, mobile apps with Flutter, and tools for developers in TypeScript.

[Portfolio](https://henry.com.mx) · [LinkedIn](https://www.linkedin.com/in/henrymendex/) · [Email](mailto:henrymendexdev@gmail.com)

## [Blogger Connector](https://github.com/7Mendez/blogger-connector)

Keep writing in **Google Blogger** and build your own frontend. I built this TypeScript SDK to query Blogger as a headless CMS without adding any runtime dependencies.

For example, here’s how to fetch up to ten items from a `products` collection.

```sh
npm install blogger-connector
```

```ts
import { createBloggerCMS } from "blogger-connector";

const cms = createBloggerCMS({
  apiKey: process.env.GOOGLE_API_KEY!,
  blogId: process.env.BLOG_ID!,
});

const { data: products } = await cms.collection("products").findMany({ limit: 10 });
```

[See the full example](https://github.com/7Mendez/blogger-connector/blob/main/examples/demo.ts) · [Read the API docs](https://github.com/7Mendez/blogger-connector/blob/main/DOCS.md) · **[Fork on GitHub](https://github.com/7Mendez/blogger-connector/fork)**
