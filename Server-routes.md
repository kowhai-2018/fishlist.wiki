All routes prefixed with `/api/v1/`.

## GET /

Gets the bundle. All other non-api routes also return the bundle.

## POST /auth/login

## POST /auth/register

## GET /fish

Returns the list of fish for populating the main page.

```json
[
  {
    "id":1,
    "name":"paua",
    "created_at":"2018-11-29 16:20:32",
    "updated_at":"2018-11-29 16:20:32"
  }
]
```

## GET /fish/:id
Returns the list of fish detail for any given fishID for fish details page.

```json
{
   "name":"paua",
   "description":"Paua (known as abalone) in other parts of the world but are different species are a New Zealand icon               and are beautiful eating.  They are a monovalve, one shell, mollusc and look like a rock under water because of growth on their shells.  Inside the shell however is the beautiful nacre used to make jewellery and other ornaments.  Mature Paua average 7-14cm but can grow to 18cm.",
   "image":"https://moana.co.nz/wp-content/uploads/2015/10/Blue-Abalone1.jpg",
   "link":"https://en.wikipedia.org/wiki/P%C4%81ua",
   "video":"https://www.youtube.com/watch?v=f01uAAAFUVY",
}
```

## POST /fish
Receives fish and fish detail data and saves it to each tables.
