# Components

## Summary

In React, you use components to encapsulate elements of your UI. Each page will consist of multiple components, and those components can contain other components as well! 

You can think of a component as a function that returns HTML, and that HTML will be shaped by the contents you pass to that function.

## MaterialUI

We are using MaterialUI as a component library, if you are ever adding a component like a button, image, text input then you should check this list to see if it exists, and use that: https://mui.com/components/

The MUI documentation is extensive and they provide code examples for every kind of configuration you need for a component.

## File Structure

The name of a component should be in PascalCase and the name of the file it's in should be PascalCase.jsx. Use default exports on components, and when importing another component you should format it like this:

`import Post from '../path/to/posts/PostController'`

A component should exist in a folder with an appropriate name and contain only these files:

post\
-PostController.jsx\
-PostView.jsx\
-post.module.scss\
-mock-data.js // only need this file if you are using mock data on the controller

## Props

Component arguments are called props. You pass in props like this:

```js
<Post data={data} showReplies />
```

Here, we are passing some object into the post component called data, which the component will use to render something. A flag called showReplies is also used as a shorthand for showReplies={true}.

The component will be formatted to accept these props like this:

```js
const Post = ({ data, showReplies = false})
```

This "destructures" the props inputs into the variables data and showReplies. Here, showReplies is an optional input which defaults to false. If you were adding a <Post /> into a page, you would have to include data={something} and you woulthatdn't have to put showReplies. 

## Passing functions as props 

One of the main use of props is to pass a function to a component, which could be a function that manipulates data in the parent. 

For example, pressing the button in the SomeComponent will trigger the onClick function in main, which increments currentState

```js
const Main = () => {
  const [currentState, setState] = useState(0)

  const onClick = () => {
    setState(currentState + 1)  
  }

  return (
    <div>{currentState}</div>
    <SomeComponent onClick={onClick} />
  )
}

const SomeComponent = ({ onClick }) = (
  <button onClick={onClick}>
    Press Me
  </button>
)
```

## Styling

We are using scss styling with modules for our components. The advantage of using modules is that styles can be defined at a component level and they will be contained to that component.

You should import and use styles like this:

```js
// post.module.scss
.container {
  display: flex
}

// PostView.jsx
import classes from './post.module.scss'
...
  return (
    <div className={classes.container}>
    ...
```

## MVC

We will utilize an MVC pattern to split our business logic from the view. Here is an example of a post component where the logic for liking a post is completely separated from the view. 

The View component should contain NO logic. If the view needs logic, then it should be delegated to the controller by passing in props.

Example: The post controller might be called from some page with a list of posts, and each post has a different id. The controller is in charge of getting the data for the post, and is also in charge of any logic that happens when a user interacts with a post. The View only contains the JSX that is displayed

```js
const PostController = ({ id }) => {
  const { data, loading } = useGetPost(id)
  const [updateLike] = useUpdateLikeMutation()

  const onLike = () => {
    // like or unlike the post depending on the existing state
    updateLike(!data.userLikedPost)
  }

  if (loading) return <div>Loading...</div>

  return <PostView data={data} onLike={onLike} />
}

export default PostController
```

```js
const PostView = ({ data, onLike }) => (
    <div>
      <span>{data.content}</span>
      <button onClick={onLike} >
        Like
      </button>
    </div>
)

export default PostView
```