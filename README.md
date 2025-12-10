# Singa Senior Web Developer recruitment assignment

## Overview

Assignment for candidates in the Singa Senior Web Developer recruitment process to demonstrate understanding of Nuxt 4 and it's development patterns.
Your task is to build an app to list song genres, and displaying selected genre in a detail page. The assignment is broken down into the following parts:

- Part 1: Data fetching: using useAsyncData
- Part 2: Pages: genre list and detail pages
- Part 3: Rendering Modes: Static about page
- Part 4: Nitro: Server ping pong endpoint

**Time estimate:** 1-2 hours

---

## API

Part 1 will require fetching data from the Singa API, so here is a brief API specification:

**Base URL:** `https://api.singa.com/v1.4/`

The API is publicly accessible without authentication.

| Endpoint            | Description                                                                                                                                                                                     |
| ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `GET /genres/`      | List all genres, no need for pagination. You can request all genres in one request with `page_size` query parameter. Genre data is fairly static, genres are not expected to change frequently. |
| `GET /genres/{id}/` | Single genre details, if needed                                                                                                                                                                 |

**Response format:**

```typescript
interface SingaGenresResponse {
  count: number;
  next: string | null;
  previous: string | null;
  results: SingaGenre[];
}

interface SingaGenre {
  id: number;
  resource_id: string;
  name: string;
  created: string;
  updated: string;
  imagebank: {
    id: number;
    title: string;
    images: string;
  };
}
```

---

## Requirements

### Part 1: Genre data composable

Create a composable that fetches genres from the Singa API, and then use the data in the genre list and detail pages. You should take the Nuxt Lifecycle into consideration here how the data is fetched and used in the pages.

**File:** `app/composables/useGenres.ts`

- Fetch from Singa API
- Use `useAsyncData`
- Caching with expiration

---

### Part 2: Pages

**Layout**

- Simple default Nuxt layout with a navigation bar to display a page title and links to index and about pages. Does not need to be responsive, no need to do a mobile specific layout.

**Components**

- Create at a single reusable genre component that can be used in the list and detail pages. No need to go too atomic with the components in this assignment.

**List Page:** `app/pages/index.vue`

- Display all genres in a list or grid view
- Input field to search/filter by name
- Error states
- Links to detail pages

**Detail Page:** `app/pages/genres/[id].vue`

- Display genre by ID
- Handle 404 errors
- Meta title and description for SEO

---

### Part 3: Static About page

**File:** `app/pages/about.vue`

- Prerendered at build time with static content (lorem ipsum etc.)
- Navigation link from other pages
- Meta title and description for SEO

---

### Part 4: Server health check endpoint

Class ping-pong endpoint for testing if the server is running and healthy. Create a server API endpoint /ping, that returns a simple JSON response with a ping property set to pong.

---

## Technical Requirements

- Use of TypeScript
- Nuxt 4 with the new `app/` directory structure
- Efficient error handling
- Clean and readable code

---

## Guidelines

- AI tools are allowed
- Nuxt modules or third party libraries are allowed if needed
- Make sure you communicate

---

## Submission

- Link to a public GitHub repository with Concise Git commit messages, or a zip/rar with the source code
- Documentation README.md
  - Your approach and decisions if not clear from the code and
  - Time spent approximately on each section
  - AI prompts used

---

Have fun, and feel free to reach out if you have any questions!

---
