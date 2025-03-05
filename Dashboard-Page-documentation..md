# Dashboard Page

## Base Explanation of the Page
The Dashboard Page serves as a central hub for users to view and manage inspections. It provides an interface where users can see their username and the number of inspections they have available. The page features a search bar that allows users to filter through the list of inspections, which is dynamically populated with data fetched from the server. This page heavily interacts with authentication systems to ensure secure access to user-specific data, and it alerts users of any unauthorized access attempts or other errors.

## Page Relations
Below is a diagram illustrating this page's relations with other pages.

```mermaid
graph LR
    A[Dashboard Page]
    B[Inspection Detail Page]
    C[Login Page]
    D[Home Page]
    A --> B
    C --> A
    A --> D
```

## Techniques and Tools Used
Several techniques and tools are employed on this page to accomplish its logic:

* **State Management and Effects:** The page uses React hooks such as `useState` and `useEffect` to manage component state and side effects. The `useEffect` hook is particularly crucial for fetching inspection data once the page loads.

* **Axios for API Requests:** Axios is used to perform HTTP requests to fetch the inspection list from the server. Requests are authenticated using Basic Authentication headers, constructed with user credentials stored in cookies.

* **Material UI for Layout and Styling:** The page utilizes Material UI components like `Grid`, `Typography`, and `TextField` to create a responsive and styled user interface. Custom styling is applied through the theme to ensure visual consistency.

* **Internationalization (i18next):** The `useTranslation` hook is employed to provide support for multiple languages, allowing dynamic text rendering based on user language preferences.

## Particular Considerations
It's crucial to mention any specific considerations that developers should be aware of:

**Authentication Handling:** The page retrieves the user token stored in cookies to authenticate API calls. It uses Basic Authentication with a default password to construct the authorization header, a potentially unconventional approach designed to work with legacy or transitional systems.

**Error Management and User Feedback:** The page includes comprehensive error handling for failed API calls. Different alert messages are triggered depending on whether an error is related to unauthorized access, missing inspection data, or general issues, providing users with clear feedback on the status of their actions.

**Secure Data Access:** The use of cookie-stored tokens necessitates secure handling of the token to prevent unauthorized access or leaks. Proper removal and invalidation of tokens are implemented to mitigate security risks in case of errors or unauthorized access detection.