# CONTEXT
* ## WHEN
  - We use context to share data that can be considered " global " for a tree of React components, such as the current authenticated user, theme, or preferred language. We can avoid passing props through intermediate elements.
* ## HOW
  - It might feel redundant to pass down the user and avatarSize props through many levels if in the end only the Avatar component really needs it. It’s also annoying that whenever the Avatar component needs more props from the top, you have to add them at all the intermediate levels too. One way to solve this issue without context is to pass down the Avatar component itself so that the intermediate components don’t need to know about the user prop:
* ## WHY
  - This inversion of control can make your code cleaner in many cases by reducing the amount of props you need to pass through your application and giving more control to the root components. 