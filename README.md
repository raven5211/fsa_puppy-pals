# Puppy Pals

![Example screenshot of the running app. A list of puppies is displayed alongside more details about a single selected puppy.](example.png)

There's a lot of boilerplate involved with setting up a React app, so let's break it down!
This activity will guide you through how to read an unfamiliar Node codebase and understand how it works.

> [!TIP]
> Try to use context clues to answer the questions, but you can always look online for the answer!
> Part of being a developer is knowing how to find the information you need.

## Instructions

1. Choose one person in your group to share their screen.
2. Everyone else should follow along and type the answers on their own computers.
3. As a team, read each question out loud and reach a consensus on the answer before moving to the next question.

## Read the package.json

Every Node project has a `package.json` file. This file contains metadata about the project,
and is the first file you should read when looking at a new codebase.

1. What is the name of this package?
2. What are the **dependencies** of this package?
3. Is `vite` a dependency or a devDependency?
4. What is the difference between a dependency and a dev dependency?
5. Make sure your terminal is in the root directory of this project.
   `pwd` should end with `PuppyPals`. What happens when you run `npm install`?
6. What is the purpose of the created `package-lock.json` file?
7. What is in the `node_modules` directory?

## Configure the environment

When multiple developers work on a project, it's important to have a consistent environment.
That way, everyone is using the same versions of the same tools. These tools are
configured with **configuration files**, which are kept alongside the codebase.

8. What are the names of the two configuration files in this project?
9. What file extension indicates that they are configuration files?
10. The config files are located in which directory?
11. Open the `.gitignore` file. Is `node_modules` ignored by git?
12. Is `src` ignored by git?
13. Why might we want to ignore the `node_modules` directory?

> [!TIP]
>
> ESLint is a tool that helps us write consistent code. It can catch syntax
> errors and enforce code style. Think of it like a spell and grammar checker for code!
> Install the [VS Code ESLint extension](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint) to start getting ESLint feedback as you code.

## Run the app

Let's run the app to see what it does!

14. What happens when you run the `dev` script with `npm run dev`?
15. What port does Vite run the app on?
16. Open your browser and navigate to `localhost:5173`. What do you see?

## Read the React code

Now that we have the app running, let's take a look at the code to see how it works.

### index.html

17. In `index.html`, what is the `id` of the only element in `<body>`?
18. Which script file does the `index.html` file load?

### main.jsx

19. In `main.jsx`, where is `createRoot` imported from?
20. How is CSS included in this application?
21. Which element in the document is used as the root of this React application?
22. What component is being rendered? What file is it coming from?

### App.jsx

23. In `App.jsx`, what is the name of our component function?
24. Where is `useState` imported from?
25. What is the initial value of the `puppies` state variable?
26. React uses syntax called **JSX**, which allows us to write HTML-like syntax
    directly in our JS files instead of using `innerHTML`. What does the
    `<PuppyDetails>` component return if there is no selected puppy?
27. What does the `<PuppyDetails>` component return if there is a selected puppy?
28. What syntax allows us to **escape** the JSX to grab the properties of the `selectedPuppy` variable?
29. What element does `<Roster>` return?
30. Notice that each `<li>` has a `key` attribute. For each item in a list,
    React needs a string or a number that uniquely identifies that item among its siblings.
    What is the key being used for each puppy?
31. How is a click event listener added to each `<li>`?
32. What happens when a puppy is clicked?
33. Why do you think we need to use the **setter** function instead of modifying the state variable directly?

> [!NOTE]
>
> This code was bootstrapped with `create-vite`. We'll be giving you starter code,
> but if you want to start a project on your own from scratch,
> read more about [scaffolding your first Vite project](https://vite.dev/guide/#scaffolding-your-first-vite-project)!
