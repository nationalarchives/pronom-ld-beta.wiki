## Backend Installation
This is the skeleton app for Pronom-backend.

How-to guide:

1. git clone https://github.com/wallscope/pronom-backend.git
2. Use ./gradlew bootRun in pronom-backend directory to launch the app.

Authentication is taken care of by Spring Security - configuration can be found in src/main/resources/application.properties
Default:
user - user
password - password

Available endpoints:

| Name                              | Endpoint                  | Template              | Description |
|---|:--|:--|---|
| 1. Home                           | /                         | index.html            | Homepage |
| 2. Search                         | /search?q={query:string}  | search.html           | Search results page |
| 3. About                          | /about                    | about.html            | About PRONOM |
| 4. FAQ                            | /faq                      | faq.html              | Frequently asked questions |
| 5. External projects              | /external-projects        | external.html         | Page about external projects |
| 6. Contact                        | /contact                  | contact.html          | Contact page |
| | | | |
| 7. Contribute to Pronom           | /contribute               | contribute.html       | Contribution information |
| 7. Make a submission              | /contribute/form          | form-choice.html      | Page where user chooses to start a new form or clone from existing PUID |
| 7.1 New format                    | /contribute/form/new      | user-form.html        | External user form page (new format) |
| 7.2 Edit/clone format             | /contribute/form/{PUID}   | user-form.html        | External user form page (clone existing) |
| | | | |
| 10. Release notes                 | /release-notes            | rel-notes-list.html   | Displays the latest release notes and links to earlier notes |
| 11. Single release                | /release-notes/{version}  | rel-notes-single.html | Displays the release notes for a specific version of pronom |
| | | | |
| 12. Droid                         | /droid                    | droid.html            | Displays information about droid and download links |
| | | | |
| 13. PUID display page             | /{PUID}                   |                       | |
| 13.1 File Format                  | /{PUID}                   | file-format.html      | Displays information on a file format |
| 13.2 Software/Vendor/Generic PUID | /{PUID}                   | generic-puid.html     | Displays information on a generic PUID entity |

## Templates

Templates are handled by the frontend project. To generate the current template files and associated styles and js:

```bash
cd ../frontend
yarn assemble # npm run can be used instead of yarn: npm run assemble
```
 This will generate the template files and place them in `src/main/resources` which is where the webserver expects them to be.
 
## Dynamic markdown content

The template files use a markdown generation system to make the content dynamic in specific parts of the website that are prone to being changed more frequently.

In order for the application to pick up the markdown files and render their contents it needs to be told where the markdown files are held.

This can be done through the `MARKDOWN_DIR` environment variable. It defaults to `md`, meaning it will look for markdown files in a directory called `md` wherever the application is run from in the filesystem.
The application assumes the directory exists, and it doesn't attempt to create it.

If a file is referenced in a template but doesn't exist, an error is logged and an empty string is returned.

## Generating a runnable jar

Spring boot comes pre-configured to output a "fat" jar which includes all resources required to run the project. To generate it run the following:

```bash
./gradlew bootJar # outputs to build/libs/${rootProject.name}-${version}.jar
```

The resulting jar will be in build/libs:

```bash
cd build/libs/
tree
.
└── pronombackend-0.0.1-SNAPSHOT.jar
```

## Building a Docker image

Once the Jar exists a Docker image can be built using the provided Dockerfile:

```bash
docker build -t pronombackend:0.0.1 .
```
## Frontend Installation
This project is meant to assist in developing the frontend for the PRONOM Linked Data Beta. It provides developer tools such as transpilation, dependency management, live-reloading and bundling/optimisation through Webpack.

The directory structure is as follows:

```sh
.
├── README.md
├── assemble.config.js │
├── common.config.js   │
├── dev.config.js      │
├── prod.config.js     └──--> Webpack configuration files
├── dist/ -------------------> Built HTML/CSS/JS/Asset files
├── package.json ------------> Project/dependency configuration
├── src
│   ├── base ----------------> Templates
│   │   ├── about.html
│   │   └── index.html
│   ├── js ------------------> Custom JS code
│   │   ├── common.js -------> Automatically injected into all pages
│   │   ├── lib
│   │   │   └── util.js
│   │   └── pages -----------> Page specific JS entry points
│   │       ├── about.js
│   │       └── index.js
│   └── styles --------------> Project styles
│       ├── about.scss
│       └── main.scss
└── yarn.lock
```

## Build

There's 2 different modes of building. Production and Assembly.

### Production

A production build is a build that is ready to be served by a HTML server. To run the build:

```sh
yarn build
```

This will generate all the code and assets and place them in `dist/`

### Assembly

An assembly build is a build that takes all the production configuration but places the generated files in the backend resources directory so they can be built into the backendJAR file. To run the build:

```sh
yarn assemble
```

This will generate all the code and assets and place them in their right places within the `../backend/src/main/resources/` directory

## Development

This project contains a setup for live-reloading and Hot Module Replacement. To start the dev server:

```sh
yarn start
```

This will start a development server on port 8080 and serve the frontend assets.

### Pug Templates support

[Pug](https://pugjs.org/) is the successor of the Jade templating engine. templates can be used as the base template language instead of HTML.
Pug allows for, among other things, the use of partials, which is why it is used here so a library of partials can be used and reused across the project.

### Adding a new page

When adding a new website page, for it to be recognised by the bundling system there are a few steps:

* Create the HTML file in `src/base`:
  * `touch src/contact.html`
* Create the js entrypoint file:
  * `touch src/js/pages/contact.js`
  * The filename should be the same as the HTML file
  * The file should be located in `src/js/pages`

This allows the bundler configuration to attach the right Javascript file to each page.

In the entry point js file, all the (S)CSS files can be imported and that will build the attached styles file for each page.

The entry point can also import exported code from other modules, such as libraries in `src/js/lib` or even NPM modules.

An example entry point js file for the contact page:

```js
import { test } from '@js/lib/test'

import '@styles/contact.scss'

const App = () => {
  console.log("contact page JS")
  test()
}

App()
```

And the example Pug file:

```pug
include partials/head.pug

h1 Hello Contact
a(href='index.html') Home
```

### Partials

Partials are handled by the Pug Templating engine. More information can be found [here](https://pugjs.org/language/inheritance.html).

The recommended usage is as follows:

```pug
//- partials/hello.pug

h1 Hello World!
```

```pug
//- index.pug

include partials/head.pug

include partials/hello.pug
a(href='index.html') Home
```

### Markdown support

For the production deployment it is required that text can be edited through a system of markdown file editing. In order to tell the server-side templating engine to render the contents of a markdown file instead of the frontend template contents, a util function was created as an extension to Thymeleaf. When developing the frontend, all one has to do is to use a thymeleaf meta attribute in combination with a call to the util function. Like so:

```pug
block content
  .unique-page-content
    article(th:utext="${@templateUtils.md('index_main')}")
```

`@templateUtils.md()` is the util function and it takes 1 argument, a string pointing to the file name of the markdown file to include in this section.

This will include the rendered markdown inside of the article tag. It is important to use the meta attribute `th:utext` as opposed to `th:text` because utext allows for unescaped HTML to be rendered.

This can be used of course for different parts of the HTML for example, if one wanted to change the `<title></title>` of a page using a markdown file, one could:

```pug
html
  head
    title(th:text="${@templateUtils.md('index_title')}")
```

And then just include the `index_title` file in the markdown directory.

#### Local development

For local development purposes, and because the server-side engine will replace the contents of the tag where th:utext or th:text are used, one can include default HTML which will be rendered while using the local devServer. Example:

```pug
block content
  .unique-page-content
    article(th:utext="${@templateUtils.md('index_main')}")
      h2 What is Pronom?
      p
        | Lorem ipsum etc
        | Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.
      h3 How to submit to Pronom?
      p
        | Lorem ipsum etc
        | Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.
```

In this case, the Lorem Ipsum text will be shown during development and in production it will be replaced with the contents of the markdown files.

## Endpoint/template map

The following table maps the applicaiton endpoint to their respective templates and a description of what the endpoint describes

| Name                              | Endpoint                  | Template              | Description |
|---|:--|:--|---|
| 1. Home                           | /                         | index.html            | Homepage |
| 2. Search                         | /search?q={query:string}  | search.html           | Search results page |
| 3. About                          | /about                    | about.html            | About PRONOM |
| 4. FAQ                            | /faq                      | faq.html              | Frequently asked questions |
| 5. External projects              | /external-projects        | external.html         | Page about external projects |
| 6. Contact                        | /contact                  | contact.html          | Contact page |
| | | | |
| 7. Contribute to Pronom           | /contribute               | contribute.html       | Contribution information |
| 7. Make a submission              | /contribute/form          | form-choice.html      | Page where user chooses to start a new form or clone from existing PUID |
| 7.1 New format                    | /contribute/form/new      | user-form.html        | External user form page (new format) |
| 7.2 Edit/clone format             | /contribute/form/{PUID}   | user-form.html        | External user form page (clone existing) |
| | | | |
| 10. Release notes                 | /release-notes            | rel-notes-list.html   | Displays the latest release notes and links to earlier notes |
| 11. Single release                | /release-notes/{version}  | rel-notes-single.html | Displays the release notes for a specific version of pronom |
| | | | |
| 12. Droid                         | /droid                    | droid.html            | Displays information about droid and download links |
| | | | |
| 13. PUID display page             | /{PUID}                   |                       | |
| 13.1 File Format                  | /{PUID}                   | file-format.html      | Displays information on a file format |
| 13.2 Software/Vendor/Generic PUID | /{PUID}                   | generic-puid.html     | Displays information on a generic PUID entity |

