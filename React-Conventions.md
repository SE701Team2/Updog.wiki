# Components (WIP)
In React, you use components to encapsulate elements of your UI. Each page will consist of multiple components, and those components can contain other components as well! 

You can think of a component as a function that returns HTML, and that HTML will be shaped by the contents you pass to that function.

We will utilize an MVC pattern to split our business logic from the view. Here is an example of a post component where the logic for liking a post is completely separated from the view. 

The post controller might be called from some page with a list of posts, and each post has a different id. We use a redux hook to get the data of the post which is passed to the post view, showing the content of the post. 

```js
export const PostController = ({ id }) => {
  const { data, loading } = useGetPost(id)
  const [updateLike] = useUpdateLikeMutation()

  const onLike = () => {
    // like or unlike the post depending on the existing state
    updateLike(!data.userLikedPost)
  }

  if (loading) return <div>Loading...</div>

  return <PostView data={data} onLike={onLike} />
}
```

```js
export const PostView = ({ data, onLike }) => {
  return (
    <div>
      <span>{data.content}</span>
      <button onClick={onLike} >
        Like
      </button>
    </div>
  )
}
```