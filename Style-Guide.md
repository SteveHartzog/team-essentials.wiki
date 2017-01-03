# Why Have Code Style Standards?
It is important for ease of maintenance and readability to have code consistency. Team Essentials implements the following tools to enable this:
  1. [.vscode\settings.json](#settings)
  2. [TSLint](#TSlint)

***

## Settings
Install Team Essentials in VS Code prior to forking it, because this project uses Team Essentials (dog fooding!). When the project is first opened the default settings will be copied from the `team.json` "default" key to the local `settings.json`. Here are the settings for this project:
  - One space before & after {

    ```Shell
    getAll() { // Space between will be inserted
    ```
  - Space after commas in lists:

    ```Shell
    let myValues = ['one','two','three'];

    // will automatically be replaced with:
    let myValues = ['one', 'two', 'three'];
    ```

  - No trailing commas

## TSLint
TS Lint is a linting tool for TypeScript. Since all of our code is TypeScript we implement the bulk of our code style requirements here. Here are the settings for this project:
  - max line length = 80
  - class names = Pascal Case
  - tabs/indent = 2 spaces
  - Interfaces = always prefix with a Capital I, e.g. IMyInterface
  - Blank lines = max of 1, extra lines will be deleted
    > Note this rule is currently ignored by VS Code, but will be enforced in code review.
  - Do not use: var, eval, empty, for...in, trailing white spaces, internal modules
  - No unreachable code allowed
  - No unused variables
  - Open braces must remain on the same line of the declaration
    ```Shell 
    getAll()
    {    // no, will be replaced on save
       ...
    }

    // Correct
    getAll() {
      ...
    }
    ```
  - ONE variable per declation:

    ```Shell
    // not allowed
    let myVar1 = 'myFirstVar', myVar2 = 'mySecondVar';

    // Instead you **must** declare them separately
    let myVar1: string = 'myFirstvar';
    let myVar2: string = 'mySecondVar';
    ```
  - You **must** use single quotes to denote strings
  - Code must be terminated with a semicolon
  - Trailing comma's are required:

    ```Shell
    // Multiline
    let thisConfig: string[] = [
      'one',
      'two',
      'three'
    ];

    // Single line
    let thisConfig: string[] = ['one', 'two', 'three']; 
    ```
    > Note this rule is currently ignored by VS Code, but will be enforced in code review.
  - Triple equals required: ===, !==