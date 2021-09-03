## Examples Integrating `k-value`

Below contains an example for each adapter with the expected options and examples of accessing each part of the API. 

### Adapters

#### MemoryAdapter

```js
const { MemoryAdapter } = require('k-value')
const kv = new MemoryAdapter()
```

#### MySQLAdapter

```js
const { MySQLAdapter } = require('k-value')
const kv = new MySQLAdapter({
  table: 'kv_table_name',
  connection: {
    host: 'hostname',
    user: 'username',
    password: 'password',
    database: 'database',
  },
  encoder: {
    use: true,
    store: 'base64',
    parse: 'utf-8'
  }
})
// You must call kv#configure() before this adapter will be usable. This is an asynchronous function. (Promise)
```

#### PostgreSQLAdapter

```js
const kv = new PostgreSQLAdapter({
  table: 'kv_table_name',
  connection: 'postgres://username:password@hostname/database',
  encoder: {
    use: true,
    store: 'base64',
    parse: 'utf-8'
  }
})
// You must call kv#configure() before this adapter will be usable. This is an asynchronous function. (Promise)
```

#### SQLiteAdapter

> While supported, we recommend using the `MySQLAdapter` if you intend to handle high-volume or if your data is of large physical size, due to the nature of SQLite using synchronous access for reading and writing operations.

```js
const { SQLiteAdapter } = require('k-value')
const kv = new SQLiteAdapter({
  client: 'sqlite3',
  connection: {
    filename: require('path').resolve(__dirname, './ci.database'),
    table: 'kv_table_name',
  },
  encoder: {
    use: true,
    store: 'base64',
    parse: 'utf-8'
  }
})
// You must call kv#configure() before this adapter will be usable. This is an asynchronous function. (Promise)
```

### Using the API

The below example is consistent across all adapters and is our standardized API. The only difference is how you initialize the adapter and which class you use for each adapter type.

```js
// Replace the MemoryAdapter and constructor with whichever Adapter you would like to use.
const { MemoryAdapter } = require('k-value')
const kv = new MemoryAdapter()

// Configure the Adapter. This is required for all persistent adapters and only needs to be called once.
await kv.configure()

// Arbitrary Complex Object
const complex = {
  buffer: Buffer.from('son of a buffer'),
  date: new Date(),
  map: new Map([['world', 'hello'], ['hello', 'world']]),
  set: new Set(['world', 'hello'])
}

await kv.clear()
/* Deletes all entries from the DB. This is destructive and cannot be reverted. */

await kv.set('example', complex)
await kv.set('random-key', 11223344)
await kv.set('expire-test', 'expire-me-pls', { lifetime: 1 }) // expires in lifetime milliseconds, resulting in undefined or default
await kv.set('delete-test', 'delete-me-pls')
await kv.set('we-can-merge', { x: 1 }) // merge objects together in the database
await kv.set('we-can-merge', { y: 2 }, { merge: true })
/* Adds Data to the Adapter */

await kv.delete('delete-test')
console.info('deleted', await kv.has('delete-test'))

console.info('get', await kv.get('example'))
/*
  get { buffer: <Buffer 73 6f 6e 20 6f 66 20 61 20 62 75 66 66 65 72>,
    date: 2020-12-24T08:03:10.217Z,
    map: Map { 'world' => 'hello', 'hello' => 'world' },
    set: Set { 'world', 'hello' } }
*/

console.info('get-default', await kv.get('never-assigned-key', { default: { x: true } }))
/*
  get { x: true }
*/

console.info('get-multi-default', await kv.get(['random-key', 'never-assigned-key'], { default: { x: true } }))
/*
  get [
    { key: 'random-key', value: 11223344 },
    { key: 'never-assigned-key', value: { x: true }) }
  ]
*/

const cache = await kv.get('example', { cache: true, cacheExpire: 30 })
// cache the result for faster access; expires after 30s
// this is automatically invalidated on the next set operation and respects the lifetime option
// you should take care to use this on **single service applications**, as it will desynchronize across multiple instances
//   and there is no way to avoid this. it was not designed to be used in a distributed and cluster environment.

const s = await kv.get('example')
s.set.add('some-more-data')
await kv.set('example', s)
/* update the stored object */

console.info('has', await kv.has('random-key'))
/* has true */

console.info('keys', await kv.keys())
/* keys [ 'example', 'random-key' ] */

```

#### Enabling Storage Encoding

When dealing with string dense complex objects, the likelihood of misaligned escape sequences may cause your JSON to become corrupted and unreadable.
To resolve this, `k-value` has designed a mode that will encode your object before storage. This allows us to rebuild your objects exactly how they were before being stored with `k-value`. This feature can be enabled by adding the following to your adapter options, which is where you do `new SomeAdapter({ ... })` This feature is not enabled with our Memory adapter, as it is unaffected.

We greatly recommend enabling this, as it provides further layers of integrity to your information. This sadly sacrifices the human readability of the information that is stored on the database, which will require you to manually decode the information or recall the data with the `Adapter#get()` action.

```js
{
  table: 'tableName',
  encoder: {
    use: true,
    store: 'base64',
    parse: 'utf-8' 
  }
}
```