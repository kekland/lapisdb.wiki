# Creating a datastore

## Creating a model

**LapisDB** is a typed document-like data storage, so it uses data models to represent data. Let's create a basic model called `Human`, which contains information like `age` and `name`.

```ts
export class Human extends Model<Human> {
  name: string;
  age: number;

  constructor(name: string, age: number) {
    super()
    this.name = name
    this.age = age
  }
}
```

See, it is really simple! No need for decorators or anything, you just write your class, make it extend from `Model` and just call `super()` in your constructor.

## Creating a datastore

Now we can create a **Datastore**, which is a class that has methods for getting, pushing, editing or deleting data.

```ts
const myDatastore = new Datastore<Human>('human', 'C:/Database/', () => Human, true)
```

Here the arguments are:
* `name`: The name of the datastore (or you can call it table / collection).
* `directory`: The directory where the datastore should be created in. Note that in this case the database itself will be in `C:\Database\human`, because it appends the datastore name after the directory.
* `type`: Just a function that returns the type of the datastore.
* `isValidated`: Whether the datastore should be validated. More on that later.

## What's next?

Now you can perform various operations on the datastore. More on that are on pages:
* [Adding data]()
* [Fetching data]()
* [Editing data]()
* [Deleting data]()

