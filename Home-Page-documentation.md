# HomePage

## Explanation of the HomePage
The HomePage serves as a fundamental hub where users can upload multiple images prior to starting the analysis. Users have the capability to rename or delete images by right-clicking on them. Additionally, from this page, users can navigate to the dashboard by clicking on the user icon located in the top right corner. They can also access the (incomplete) search page via the side menu.

## Page Relations
Below is a diagram illustrating this page's relations with other pages, components and stores.

```mermaid
graph LR
    A[HomePage]
    B[Dropzone]
    C[FileList]
    D[LoadingButton]
    E[useUploadedFilesStore]
    F[useLabelDataStore]
    G[useRouter]
    H[useTranslation]

    A --> B
    A --> C
    A --> D
    A --> E
    A --> F
    A --> G
    A --> H
```

## Techniques and Tools Used
* **Dropzone Component:** The Dropzone component is used for handling file uploads. It provides a user-friendly interface to drag and drop files, making the file upload process intuitive and efficient. This tool is essential for enabling users to quickly load multiple images for analysis.

* **FileList Component:** This component manages the display of uploaded files, allowing users to easily view, rename, or delete their selections. Utilizing a dedicated component for this purpose helps keep the codebase modular and maintainable.

* **LoadingButton Component:** The LoadingButton is utilized to enhance user feedback by indicating the submission process's progression. This component prevents duplicate submissions and improves user experience by showing a loading state during critical operations.

* **State Management with useUploadedFilesStore and useLabelDataStore:** These custom hooks manage and share state across components, ensuring consistency and synchronization of data, such as uploaded files and label data, throughout the page. Leveraging state management techniques helps in maintaining a clean separation of concerns and promotes scalability.

* **Routing with useRouter:** The useRouter hook from Next.js aids in dynamic navigation, allowing smooth transitions between the home page and other sections like the dashboard or label data validation. This tool is crucial for maintaining proper routing logic.

* **Localization with useTranslation:** This hook facilitates internationalization by providing an easy way to display localized strings based on the user's language preference. It enhances the accessibility of the application to a wider audience.

## Particular Considerations

**Particular Technological Choice:** One specific choice in this implementation is the use of Redux for state management instead of more localized React state management hooks. This decision was made to provide a centralized and consistent state management approach across the entire application. Redux offers a predictable state container that makes it easier to manage complex state interactions, such as those required for image uploads and label data management, while ensuring that changes are traceable and the state remains consistent throughout the application.

**Workarounds or Tricks:**  A notable workaround in the HomePage is the use of the useEffect hook to reset uploaded files and label data on component mount. This ensures that the state is always cleanly reset when the user navigates to the HomePage, circumventing potential issues of stale data from previous interactions that could cause unexpected behavior. This implementation provides a straightforward solution to maintain state consistency and reliability across user sessions.