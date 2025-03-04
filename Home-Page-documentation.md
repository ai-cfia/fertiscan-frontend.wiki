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
Several techniques and tools are employed on this page to accomplish its logic:

* **Technique/Tool 1:** Explain how and why this tool is used. For example, if specific JavaScript libraries are used to manipulate the DOM or manage state, mention them.
* **Technique/Tool 2:** Describe design choices, such as the use of specific frameworks or architectures, and how they help solve particular challenges on this page.

## Particular Considerations
It's crucial to mention any specific considerations that developers should be aware of:

**Particular Technological Choice:** For example, if cookies are used instead of common browser storage to store information due to specific restrictions (like security constraints or privacy policies), this should be documented along with the reasons for this choice.

**Workarounds or Tricks:** If certain solutions have been adopted to address technical limitations or bugs, explain how and why they were used.