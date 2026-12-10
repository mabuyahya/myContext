# React frontend quick reference

## Building a page

| Concept | How it works |
| --- | --- |
| Components and JSX | A component is a function that returns JSX describing part of the UI. A page can combine smaller components such as a search box, list, and dialog. |
| Props and callbacks | A parent passes values to a child through props. It can also pass a function such as `onSelect` for the child to call when someone picks an item. |
| Local state (`useState`) | State remembers values between renders. With `const [isOpen, setIsOpen] = useState(false)`, a button can call `setIsOpen(true)` to show a dialog. |
| Controlled inputs | `value={query}` shows the current state in an input. `onChange={e => setQuery(e.target.value)}` updates that state as the user types. |
| Conditional rendering and lists | Use a condition to choose what appears. Use `items.map(...)` to render repeated elements and a stable `key`, such as `item.id`, to identify each one. |
| Effects (`useEffect`) | An effect synchronizes a component with something outside React. For debounced search, an effect depending on `[query]` starts a timer after the query changes. Its cleanup cancels the timer if the user types again or leaves the page. |
| Custom hooks and Context | A custom hook such as `useSearch` packages reusable state and behavior. Context lets components read a shared value, such as the current theme, from a provider higher in the tree. |

## Data, navigation, and styling

- **Mock data** uses sample records from a JSON file or a JavaScript module. Giving those records the same fields as the expected API response lets the same component render preview and live data.
- **API services** group request functions that use `fetch`. The page can show a loading indicator while waiting, an error if the request fails, an empty state for zero results, or the returned records.
- **React Router** maps URLs to page components. A shared layout can keep navigation visible while its `<Outlet />` renders the matching child page.
- **CSS** styles elements through `className`. CSS variables keep colors and spacing consistent across components.

## Example folder structure

```text
src/
  main.jsx     Starts React and mounts the app
  App.jsx      Composes the app and its routes
  pages/       Screens reached through routes
  layouts/     Structure shared by several pages
  components/  Reusable UI pieces
  hooks/       Custom React hooks
  context/     Shared values and providers
  data/        Mock records and static content
  services/    API request functions
  utils/       Helpers for formatting and validation
  styles/      Theme, component, and page CSS
```
