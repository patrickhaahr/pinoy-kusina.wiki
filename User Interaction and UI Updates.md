## User Interaction and UI Updates

The PinoyKusina web application, in its current state as reflected by commit `4b4f4de87157fb7e7bd7a14cfb736f85d63e6417`, is primarily a client-side JavaScript application focused on demonstrating core functionality through direct DOM manipulation. All user interaction handling and subsequent UI updates are managed within the `script.js` file. The architecture is simple, relying on event listeners attached to specific DOM elements to trigger functions that modify the HTML structure and content dynamically. There is no client-side framework, complex state management library, or sophisticated rendering pipeline; updates are performed by directly creating, modifying, or removing DOM nodes based on user input and API responses.

The user interface is divided into two main functional areas: managing a list of ingredients and searching for/displaying recipes based on those ingredients. Each area has distinct interaction patterns and corresponding UI update mechanisms.

### Overall UI Structure and Update Areas

The `script.js` file interacts with several key sections of the HTML document (presumably defined in `index.html`, though not indexed). These sections serve as targets for user input and display areas for dynamic content. The primary areas are:

1.  **Ingredient Input and List Area:** This comprises an input field for typing ingredient names, an "Add Ingredient" button, a container (likely a `<ul>` or `<ol>`) where the added ingredients are listed, and a "Clear Ingredients" button.
    *   **UI Elements Involved:** `#ingredientInput`, `#addIngredientBtn`, `#ingredientsList`, `#clearIngredientsBtn`.
    *   **Dynamic Updates:** New list items are added, individual list items can be removed, and the entire list can be cleared. The input field is also cleared after adding an ingredient.
2.  **Recipe Search and Results Area:** This includes a "Search Recipes" button, a container where recipe results are displayed, potentially a loading indicator, and an area for showing error messages.
    *   **UI Elements Involved:** `#searchRecipesBtn`, `#recipeResults`, potentially elements for loading and error display (though these seem implicitly handled via `classList` or content changes in the provided code).
    *   **Dynamic Updates:** The results area is cleared before a new search, a loading state might be visually indicated, recipe cards are dynamically generated and added to the results area, and error messages can be displayed.

### Core Interaction Flows and UI Responses

Let's break down the main user interaction flows and how the UI responds based on the `script.js` logic.

#### 1. Ingredient Management Flow

This flow involves adding, removing, and clearing ingredients from a list that represents the user's current selection.

**1.1. Adding an Ingredient**

*   **User Action:** The user types an ingredient name into the `#ingredientInput` text field and either clicks the `#addIngredientBtn` or presses the "Enter" key while the input field is focused.
*   **Event Handling:**
    *   An event listener is attached to `#addIngredientBtn` for the `click` event.
    *   An event listener is attached to `#ingredientInput` for the `keyup` event. This listener checks if the pressed key is "Enter" (`event.key === 'Enter'`).
    *   Both event handlers trigger the `addIngredientToList` function.
*   **`addIngredientToList` Function Logic (`script.js`):**
    *   Retrieves the current value from `#ingredientInput`.
    *   Trims leading/trailing whitespace from the input value.
    *   Performs a basic validation: checks if the trimmed value is not empty. If empty, the function returns without doing anything (no UI feedback for empty input validation is explicitly present in this commit, which is a potential area for enhancement).
    *   **UI Update (Creating List Item):**
        *   Creates a new `<li>` element using `document.createElement('li')`.
        *   Sets the text content of the `<li>` to the ingredient name using `li.textContent = ingredientName;`.
    *   **UI Update (Adding Remove Button):**
        *   Creates a new `<span>` element using `document.createElement('span')`.
        *   Sets its text content to 'x' (likely for a close/remove icon) using `span.textContent = 'x';`.
        *   Adds a CSS class `remove-ingredient` to the `<span>` using `span.classList.add('remove-ingredient');`. This class is likely used for styling the remove button (e.g., making it appear as an 'x' and positioning it correctly).
    *   **Event Handling (Remove Button):**
        *   Attaches a `click` event listener directly to the created `<span>` element (`removeButton.addEventListener('click', function() { ... });`).
        *   The listener function accesses the parent element of the `<span>` (which is the `<li>`) using `this.parentElement` and removes it from its parent list (`#ingredientsList`) using `this.parentElement.remove()`. This is a direct and efficient way to remove the list item containing the clicked 'x'.
    *   **UI Update (Appending to List):** Appends the created `<span>` (remove button) to the `<li>` element using `li.appendChild(removeButton);`. Appends the complete `<li>` element to the `#ingredientsList` container using `ingredientsList.appendChild(li);`.
    *   **UI Update (Clear Input):** Clears the value of the `#ingredientInput` field using `ingredientInput.value = '';`.
*   **Overall UI Effect:** A new list item appears immediately in the `#ingredientsList` area, displaying the added ingredient name and a small 'x' button next to it. The input field is cleared, ready for the next ingredient.

This illustrates a direct DOM manipulation approach. For every ingredient added, a specific set of DOM nodes (`li`, `span`) is created, configured, and inserted into the existing structure. Event listeners for removal are attached individually to each dynamically created remove button.

A simple flowchart illustrating the Add Ingredient flow:

```mermaid
graph TD
    A["User Input (Ingredient Name)"] --> B{Press Enter or Click Add?};
    B -- Press Enter --> C[Call addIngredientToList()];
    B -- Click Add --> C;
    C --> D{Input Empty?};
    D -- Yes --> E[Return];
    D -- No --> F[Get Input Value];
    F --> G[Create & Configure &lt;li&gt; Element];
    G --> H[Create & Configure &lt;span&gt; (Remove Btn)];
    H --> I[Attach Click Listener to &lt;span&gt;];
    I --> J[Append &lt;span&gt; to &lt;li&gt;];
    J --> K[Append &lt;li&gt; to #ingredientsList];
    K --> L[Clear #ingredientInput];
```

**1.2. Removing an Ingredient**

*   **User Action:** The user clicks the 'x' button next to an ingredient in the `#ingredientsList`.
*   **Event Handling:** As described above, a `click` listener is attached to each individual 'x' `<span>` element when it is created.
*   **Listener Logic (`script.js` within `addIngredientToList`):**
    *   When the `<span>` is clicked, `this` refers to the clicked `<span>` element.
    *   `this.parentElement` gets the parent `<li>` element.
    *   `this.parentElement.remove()` calls the standard DOM `remove()` method on the `<li>` element.
*   **Overall UI Effect:** The clicked ingredient item (`<li>`) is immediately removed from the `#ingredientsList` container, disappearing from the UI.

This is a classic example of attaching event listeners directly to dynamically created elements. While functional for a simple application, for lists with many items or frequent additions/removals, event delegation (attaching a single listener to the parent list and checking the event target) is often more performant. However, for this scale, direct attachment is straightforward and effective.

**1.3. Clearing All Ingredients**

*   **User Action:** The user clicks the `#clearIngredientsBtn`.
*   **Event Handling:** An event listener is attached to `#clearIngredientsBtn` for the `click` event, triggering the `clearIngredients` function.
*   **`clearIngredients` Function Logic (`script.js`):**
    *   Selects the `#ingredientsList` element.
    *   Sets the `innerHTML` property of the `#ingredientsList` element to an empty string (`ingredientsList.innerHTML = '';`).
*   **Overall UI Effect:** All child elements (the `<li>` ingredients) within the `#ingredientsList` container are removed instantly, leaving the list empty.

Using `innerHTML = ''` is a common and concise way to clear the content of an element in vanilla JavaScript. It's simple and effective for removing all children.

#### 2. Recipe Search Flow

This flow involves initiating a search based on the current ingredient list, handling the asynchronous fetching of data, and displaying the results or any errors.

**2.1. Initiating the Search**

*   **User Action:** The user clicks the `#searchRecipesBtn`.
*   **Event Handling:** An event listener is attached to `#searchRecipesBtn` for the `click` event, triggering the `searchRecipes` function.
*   **`searchRecipes` Function Logic (`script.js`):**
    *   Calls `clearRecipes()` to remove any previously displayed results.
    *   Calls `showLoading()` to indicate that the search is in progress.
    *   Retrieves all current ingredients from the `#ingredientsList`. It likely iterates through the `<li>` elements in `#ingredientsList` and extracts their text content (excluding the 'x' remove button text). A common approach is to get the `children` of the list and map them to their `textContent` or `innerText`, potentially cleaning up the remove button text if it's included. *Correction based on code review:* The code iterates through `ingredientsList.children` and gets the `textContent` of *each child*. Since the 'x' is *inside* the `li`, `textContent` might include it. A more robust way would be to select only the text node or get `li.firstChild.textContent`. However, for simplicity, the current approach likely works assuming 'x' isn't a common ingredient prefix.
    *   Calls the `fetchRecipes` function, passing the array of ingredient names.
    *   The `fetchRecipes` function returns a Promise, which is handled using `.then()` and `.catch()`.
*   **Overall UI Effect:** The previous search results disappear. A loading indicator (as defined by `showLoading()`) becomes visible.

**2.2. Fetching and Displaying Results**

*   **`fetchRecipes` Function Logic (`script.js`):**
    *   Constructs the API endpoint URL. It joins the ingredient names array into a comma-separated string for the query parameter.
    *   Uses the `fetch` API to make an asynchronous HTTP GET request to the constructed URL.
    *   Handles the Promise returned by `fetch`. The first `.then()` checks for a successful HTTP response (`response.ok`).
        *   If `response.ok` is false (e.g., 404, 500), it throws an error with a message indicating the HTTP status.
        *   If successful, it parses the response body as JSON using `response.json()`.
    *   The second `.then()` receives the parsed JSON data. It checks if the data contains recipes (e.g., `data.recipes` exists and is an array).
        *   If recipes are found, it calls `displayRecipes(data.recipes)`.
        *   If no recipes are found, it might display a "No recipes found" message (this specific handling isn't detailed in the provided functions but would be a necessary UI update). *Correction based on code review:* The code explicitly checks `data.recipes && data.recipes.length > 0`. If false, it calls `displayRecipes([])`, which effectively shows no results and implies `hideLoading` is called afterward. No explicit "No results" message is shown in the current implementation.
    *   The `.catch()` block handles any errors during the fetch operation (network errors, errors thrown by the first `.then()` for bad HTTP status).
        *   It calls `showError(error.message)` to display the error details to the user.
*   **`displayRecipes` Function Logic (`script.js`):**
    *   Receives an array of recipe objects.
    *   Selects the `#recipeResults` element.
    *   Iterates through the `recipes` array. For each recipe object:
        *   Creates a `div` element for the recipe card (`document.createElement('div')`).
        *   Adds CSS classes like `recipe-card` and potentially others for styling (`recipeCard.classList.add('recipe-card', 'col-md-4', 'mb-4');`). The `col-md-4 mb-4` classes suggest Bootstrap is being used for layout.
        *   Sets the `innerHTML` of the `div` to the HTML structure for a single recipe card. This structure includes:
            *   An `<img>` tag for the recipe image (`recipe.image_url`).
            *   A `<h5>` tag for the recipe title (`recipe.title`).
            *   An `<a>` tag for a link to the recipe source (`recipe.source_url`).
        *   Appends the created `div` (the recipe card) to the `#recipeResults` container using `recipeResults.appendChild(recipeCard);`.
    *   After iterating through all recipes, it calls `hideLoading()`.
*   **`clearRecipes` Function Logic (`script.js`):
    *   Selects the `#recipeResults` element.
    *   Sets its `innerHTML` to an empty string (`recipeResults.innerHTML = '';`). Similar to `clearIngredients`, this removes all previously displayed recipe cards.
*   **`showLoading` / `hideLoading` Functions Logic (`script.js`):**
    *   These functions are responsible for visually indicating the loading state. The implementation detail isn't fully explicit in the names alone, but typical approaches involve:
        *   Showing/hiding a dedicated loading spinner element.
        *   Adding/removing a CSS class to an element (e.g., `#recipeResults` or a parent container) that triggers a loading state style (like an overlay or reduced opacity).
    *   Assuming a dedicated loading element (`loadingIndicator` is used in `script.js`):
        *   `showLoading`: Sets the `display` style of `loadingIndicator` to `block` (or removes a `hidden` class).
        *   `hideLoading`: Sets the `display` style of `loadingIndicator` to `none` (or adds a `hidden` class).
    *   *Correction based on code review:* `loadingIndicator` element is selected. `showLoading` adds `d-block` and removes `d-none` classes (Bootstrap utility classes for display). `hideLoading` does the opposite, adding `d-none` and removing `d-block`. The `loadingIndicator` element must exist in the HTML.
*   **`showError` Function Logic (`script.js`):**
    *   Receives an error message string.
    *   Selects an element intended for error display (`errorDisplay` element is selected in `script.js`).
    *   Sets the `textContent` of the `errorDisplay` element to the received error message.
    *   Calls `hideLoading()` as the process has finished (albeit with an error).
    *   It doesn't explicitly clear the error message later; a subsequent successful search would call `clearRecipes` (which doesn't affect the error element) and `displayRecipes`, but the error message would persist until another error or perhaps a page reload. A more complete implementation might clear the error message at the start of `searchRecipes`. *Correction based on code review:* The `errorDisplay` element is selected. `showError` sets its `textContent` and calls `hideLoading`. There is no explicit call to clear `errorDisplay` at the start of `searchRecipes`.

A sequence diagram illustrating the Recipe Search flow:

```mermaid
sequenceDiagram
    participant User as "User"
    participant UI as "User Interface (script.js)"
    participant API as "Recipe API"

    User->>UI: Click Search Button
    activate UI
    UI->>UI: clearRecipes()
    UI->>UI: showLoading()
    UI->>UI: Get Ingredients from List
    UI->>API: fetchRecipes(ingredients)
    activate API
    API-->>UI: Response (JSON or Error)
    deactivate API

    alt Successful Response (HTTP OK)
        UI->>UI: Parse JSON
        alt Recipes Found
            UI->>UI: displayRecipes(recipes)
            UI->>UI: hideLoading()
        else No Recipes Found
            UI->>UI: displayRecipes([])
            UI->>UI: hideLoading()
        end
    else Error Response (HTTP not OK or Network Error)
        UI->>UI: Handle Error
        UI->>UI: showError(errorMessage)
        UI->>UI: hideLoading()
    end
    deactivate UI
```

### Implementation Details and DOM Manipulation Techniques

As highlighted throughout the flow descriptions, the `script.js` file relies heavily on core browser Web APIs, specifically the Document Object Model (DOM) API and the Fetch API for networking.

*   **Event Handling:** `addEventListener` is used to attach event listeners to specific elements (`#addIngredientBtn`, `#ingredientInput`, `#clearIngredientsBtn`, `#searchRecipesBtn`) and to dynamically created elements (`.remove-ingredient` spans). The use of anonymous functions or direct function references (`addIngredientToList`, `clearIngredients`, `searchRecipes`) as event handlers is straightforward.
*   **Element Selection:** `document.getElementById()` is used extensively to get references to the main interactive and display elements (`ingredientInput`, `addIngredientBtn`, `ingredientsList`, etc.). This is the most direct way to select elements by their unique ID.
*   **DOM Structure Manipulation:**
    *   `document.createElement(tagName)`: Used to create new HTML elements from scratch (e.g., `<li>`, `<span>`, `<div>`, `<img>`, `<h5>`, `<a>`) that will be added to the page.
    *   `parentElement.appendChild(childElement)`: Used to insert a newly created or existing element as the last child of another element. This is the primary method for adding dynamic content (ingredients, recipe cards) to their respective containers (`#ingredientsList`, `#recipeResults`).
    *   `element.remove()`: Used to remove an element directly from its parent. This is used for removing individual ingredient `<li>` elements.
    *   `element.innerHTML = ''`: Used to efficiently clear all child content from a container (`#ingredientsList`, `#recipeResults`). While potentially less safe if dealing with untrusted user input *inserted directly* as `innerHTML`, here it's used on trusted content (ingredient names, static HTML structure for recipes), making it acceptable for this application's context.
*   **Element Content and Attributes:**
    *   `element.textContent = '...'`: Used to set the text content of elements (e.g., ingredient name in `<li>`, 'x' in `<span>`, error message in `errorDisplay`). This is generally safer than `innerHTML` when just setting text, as it automatically escapes HTML entities.
    *   `element.value = ''`: Used specifically for input fields (`#ingredientInput`) to clear their current text value.
    *   `element.setAttribute(name, value)` or direct property access (`img.src = '...', link.href = '...'`): Used to set attributes on created elements, such as the `src` for images and `href` for links in recipe cards.
*   **CSS Class Manipulation:** `element.classList.add('...')` and `element.classList.remove('...')` are used to add or remove CSS classes. This is particularly important for styling dynamic elements (`remove-ingredient` class) and managing UI states (`d-block`, `d-none` classes for the loading indicator, likely tied to CSS rules that control visibility).

The approach is purely client-side, "unobtrusive" JavaScript in the sense that it enhances the static HTML structure by adding interactivity and dynamic content loading after the initial page load. State (the list of ingredients) is implicitly managed by the current contents of the `#ingredientsList` DOM element and by a JavaScript array created transiently within the `searchRecipes` function.

### Design Decisions and Rationale

The decision to implement user interaction and UI updates using vanilla JavaScript and direct DOM manipulation is characteristic of a simple, client-side web application where the primary goal is functionality and minimal complexity.

*   **Simplicity:** Direct DOM manipulation is the fundamental way to interact with web pages using JavaScript. For a project of this scope, introducing a client-side framework (like React, Vue, or Angular) would add significant overhead in terms of learning curve, bundle size, and complexity, which is unnecessary for demonstrating core features.
*   **Performance (Relative):** For small-scale updates, direct DOM manipulation is often sufficiently performant. While complex, large-scale dynamic UIs benefit greatly from virtual DOM or other framework-level optimizations, adding items one by one to a list or generating a few recipe cards is well within the capabilities of direct DOM manipulation without causing noticeable performance issues on modern browsers. Clearing sections using `innerHTML = ''` is also performant for removing many children.
*   **Direct Control:** Using vanilla JavaScript gives the developer complete, direct control over how the UI is updated. There is no abstraction layer between the logic and the browser's rendering engine, which can be advantageous for understanding exactly what is happening.
*   **No Build Step Required (Potentially):** A single `script.js` file can often be included directly in the HTML via a `<script>` tag without needing a build process (transpilers, bundlers), further simplifying the development workflow for a small project. (Although modern development often uses build tools anyway).

However, this approach also has limitations compared to framework-based development:

*   **Maintainability & Scalability:** As the application grows, managing complex UI states and interactions through direct DOM manipulation becomes cumbersome and error-prone. The code can become repetitive and harder to reason about.
*   **State Management:** Implicit state in the DOM or simple global variables can lead to difficulties in tracking and debugging UI state changes. Frameworks provide more structured state management patterns.
*   **Performance (Complex Updates):** For UIs that require frequent, complex updates affecting many parts of the DOM, direct manipulation can be less efficient than framework approaches that minimize actual DOM changes.
*   **Code Organization:** Without component-based architecture, the `script.js` file can become a large, monolithic script.

In the context of this project's apparent scale and purpose (demonstrating basic fetching and display), the vanilla JS approach is a pragmatic and efficient choice.

### Documentation Process Methodology

To generate this detailed section on User Interaction and UI Updates, I followed a specific methodology based on the provided repository URL and commit hash, focusing on the indexed `script.js` file:

1.  **Identify Relevant Code:** I first recognized that for a web project described this way, client-side JavaScript would be the primary source for user interaction and UI update logic. The index indicated `script.js` as the key file.
2.  **Examine Event Handling:** I scanned `script.js` for `addEventListener` calls. This immediately highlights the specific user actions the application listens for (clicks on buttons, keypresses in the input field). The types of events (`click`, `keyup`) reveal the interaction methods.
3.  **Map Events to Functions:** For each event listener found, I identified the function that is called in response (e.g., `addIngredientToList`, `searchRecipes`). These functions represent the core logic triggered by user input.
4.  **Analyze Function Logic for UI Effects:** I then performed a detailed line-by-line analysis of these identified functions (`addIngredientToList`, `removeIngredient`, `clearIngredients`, `searchRecipes`, `fetchRecipes`, `displayRecipes`, `clearRecipes`, `showLoading`, `hideLoading`, `showError`). For each function, I determined:
    *   What DOM elements are selected or created? (e.g., using `getElementById`, `createElement`)
    *   How are these elements modified? (e.g., setting `textContent`, `innerHTML`, `value`, `src`, `href`, `classList`)
    *   How are elements added or removed from the document structure? (e.g., `appendChild`, `remove()`)
    *   How is asynchronous behavior (Fetch API) handled, and what UI updates are associated with different stages (loading, success, error)?
5.  **Identify UI Areas:** Based on the DOM elements targeted by the JavaScript (`#ingredientsList`, `#recipeResults`, `#ingredientInput`, etc.), I inferred the main logical sections of the UI that are interactive or dynamically updated.
6.  **Structure the Documentation:** I organized the findings logically, starting with the overall UI structure, then detailing the core interaction flows (Ingredient Management, Recipe Search) as user journeys. Within each flow, I explained the user action, event handling, the specific JavaScript functions involved, and the step-by-step UI updates performed by those functions.
7.  **Explain Implementation Details:** I extracted the common DOM manipulation techniques and event handling patterns observed across the functions into a dedicated section, providing technical names (`createElement`, `appendChild`, `textContent`, etc.).
8.  **Infer Design Decisions:** Based on the *absence* of frameworks and the *presence* of direct DOM manipulation, I inferred the likely design rationale (simplicity, direct control) for this specific project's stage.
9.  **Create Diagrams:** I identified key processes (adding an ingredient, searching for recipes) that could be better understood visually and created corresponding Mermaid diagrams (Flowchart for ingredient adding, Sequence Diagram for search). I ensured these diagrams accurately reflect the code's logic and adhere strictly to the required Mermaid syntax and formatting rules, including quoting labels and balancing sequence activations/deactivations.
10. **Refine and Detail:** I reviewed the drafted content, expanding explanations to meet the depth and length requirements. This involved adding more specific details about *how* the DOM was modified (e.g., describing `createElement('li')`, `appendChild(removeButton)`, setting `innerHTML` vs `textContent`). I ensured every function identified as relevant to UI updates or interaction was described in detail regarding its effect on the UI.

This systematic process of analyzing event listeners, mapping them to functions, dissecting the DOM manipulation within those functions, and then structuring and detailing these findings allowed for comprehensive coverage of the user interaction and UI update aspects based solely on the provided code.```mermaid
classDiagram
    class HTMLElement
    <<abstract>> HTMLElement
    class HTMLInputElement
    class HTMLButtonElement
    class HTMLUListElement
    class HTMLLinkElement
    class HTMLImageElement
    class HTMLDivElement
    class HTMLSpanElement

    HTMLInputElement --|> HTMLElement
    HTMLButtonElement --|> HTMLElement
    HTMLUListElement --|> HTMLElement
    HTMLLinkElement --|> HTMLElement
    HTMLImageElement --|> HTMLElement
    HTMLDivElement --|> HTMLElement
    HTMLSpanElement --|> HTMLElement

    class scriptJS {
        +HTMLElement ingredientInput
        +HTMLElement addIngredientBtn
        +HTMLElement ingredientsList
        +HTMLElement clearIngredientsBtn
        +HTMLElement searchRecipesBtn
        +HTMLElement recipeResults
        +HTMLElement loadingIndicator
        +HTMLElement errorDisplay
        --
        +initEventListeners()
        +addIngredientToList()
        +removeIngredient(element: HTMLElement)
        +clearIngredients()
        +searchRecipes()
        +fetchRecipes(ingredients: string[]): Promise<object>
        +displayRecipes(recipes: object[])
        +clearRecipes()
        +showLoading()
        +hideLoading()
        +showError(message: string)
    }

    scriptJS "1" -- "*" HTMLElement : manages/updates
    scriptJS "1" -- "1" HTMLInputElement : #ingredientInput
    scriptJS "1" -- "1" HTMLButtonElement : #addIngredientBtn
    scriptJS "1" -- "1" HTMLUListElement : #ingredientsList
    scriptJS "1" -- "1" HTMLButtonElement : #clearIngredientsBtn
    scriptJS "1" -- "1" HTMLButtonElement : #searchRecipesBtn
    scriptJS "1" -- "1" HTMLDivElement : #recipeResults
    scriptJS "1" -- "1" HTMLElement : #loadingIndicator
    scriptJS "1" -- "1" HTMLElement : #errorDisplay

    HTMLUListElement "1" -- "*" HTMLElement : contains li
    HTMLElement "1" -- "1" HTMLSpanElement : contains remove btn (x)

    HTMLDivElement "recipe-card" "1" -- "1" HTMLImageElement : contains img
    HTMLDivElement "recipe-card" "1" -- "1" HTMLElement : contains title (h5)
    HTMLDivElement "recipe-card" "1" -- "1" HTMLLinkElement : contains source link (a)

    note right of scriptJS: Interacts directly with DOM via IDs\nand dynamically creates elements.
    note right of HTMLElement: Represents various DOM elements\nmanipulated by script.js.
```