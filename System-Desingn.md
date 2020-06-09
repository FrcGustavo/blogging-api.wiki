## Context Index

[Data Structures]()

## Data Structures

These are the data structures but not all data is always returned

### Post

```
{
    id: string,
    user: string,
    userCover: string,
    username: string,
    title: string,
    cover: string,
    body: string,
    description: string,
    slug: string,
    keywords: [string],
    views: number,   
    timeShared: number,
    likes: number,
    isPublic: boolean,
    isDisabled: boolean,
    createdAt: date,
    updatedAt: date
}
```

### User
```
{
    id: string,
    firstName: string,
    lastName: string,
    username: string,
    cover: string,
    email: string,
    password: string,
    type: string,
    isDisabled: boolean,
    createdAt: date,
    updatedAt: date
}
```

### Comments
```
{
    id: string,
    post: string,
    postTitle: string,
    user: string,
    userCover: string,
    username: string,
    body: string,
    isDisabled: boolean,
    createdAt: date,
    updatedAt: date
}
```