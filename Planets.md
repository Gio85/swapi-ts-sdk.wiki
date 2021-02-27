In order to fetch the data, the following methods can be used;

- `getSchema()` which will return the resource schema
- `read()` which will return the single resource
- `list()` which will return the resources list
- `getWookiee()` which will return.. Wookiee!! 

Examples:  

```
  // Get the instance of the client
  const client = ApiClient.getInstance()

  const people = await client.planets.list({ search: 'Tatooine' })
  const people = await client.planets.list({ page: 3 })
  const peopleSchema = await client.planets.getSchema()
  const singlePerson = await client.planets.read('1')
  const lukeWookie = await client.planets.getWookiee('1')
```