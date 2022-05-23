### Structure concept
- The **root** of the repository contains documentation, content for GitHub, and non-program content.
- The Vue 3 project on which the **front end** is written with Vue can be found in the **website directory**.
- The **back end**, which was written in JavaScript with Express.js, is located in the **server directory**. MongoDB was used as the database.

***

### File explanations
```
📦Profiles >> The GitHub repository
 ┣ 📂.github >> The GitHub ecosystem files
 ┃ ┣ 📂ISSUE_TEMPLATE >> GitHub issue templates
 ┃ ┃ ┣ 📜bug_report.yml
 ┃ ┃ ┣ 📜config.yml
 ┃ ┃ ┗ 📜feature_request.yml
 ┃ ┣ 📂workflows >> GitHub Actions workflows
 ┃ ┃ ┣ 📜codeql-analysis.yml
 ┃ ┃ ┣ 📜dependency-review.yml
 ┃ ┃ ┗ 📜greetings.yml
 ┃ ┣ 📜dependabot.yml >> Dependency updater
 ┃ ┣ 📜profiles-header.png >> Header image as GitHub documentation content
 ┃ ┗ 📜pull_request_template.md
 ┣ 📂docs >> Contribution guidelines
 ┃ ┣ 📜code_of_conduct.md
 ┃ ┗ 📜contributing.md
 ┣ 📂server >> The back end
 ┃ ┣ 📂database
 ┃ ┣ 📜.gitignore
 ┃ ┗ 📜package.json
 ┣ 📂website > The front end
 ┃ ┣ 📂node_modules
 ┃ ┃ ┗ 📜toomuch.txt
 ┃ ┣ 📂public
 ┃ ┃ ┣ 📜favicon.ico
 ┃ ┃ ┗ 📜index.html
 ┃ ┣ 📂src
 ┃ ┃ ┣ 📂assets
 ┃ ┃ ┃ ┣ 📂style
 ┃ ┃ ┃ ┃ ┗ 📜global.css
 ┃ ┃ ┃ ┗ 📜logo.png
 ┃ ┃ ┣ 📂components
 ┃ ┃ ┃ ┣ 📂static
 ┃ ┃ ┃ ┃ ┣ 📜FooterComponent.vue
 ┃ ┃ ┃ ┃ ┗ 📜HeaderComponent.vue
 ┃ ┃ ┃ ┗ 📜WelcomeMessage.vue
 ┃ ┃ ┣ 📂router
 ┃ ┃ ┃ ┗ 📜index.js
 ┃ ┃ ┣ 📂views
 ┃ ┃ ┃ ┣ 📂profile
 ┃ ┃ ┃ ┃ ┣ 📜ForgetPassword.vue
 ┃ ┃ ┃ ┃ ┣ 📜ProfileView.vue
 ┃ ┃ ┃ ┃ ┣ 📜SettingsView.vue
 ┃ ┃ ┃ ┃ ┣ 📜SignInView.vue
 ┃ ┃ ┃ ┃ ┗ 📜SignUpView.vue
 ┃ ┃ ┃ ┣ 📜404.vue
 ┃ ┃ ┃ ┣ 📜HomeView.vue
 ┃ ┃ ┃ ┣ 📜ImprintView.vue
 ┃ ┃ ┃ ┗ 📜PrivacyPolicyView.vue
 ┃ ┃ ┣ 📜App.vue
 ┃ ┃ ┗ 📜main.js
 ┃ ┣ 📜.browserslistrc
 ┃ ┣ 📜.gitignore
 ┃ ┣ 📜jsconfig.json
 ┃ ┣ 📜package-lock.json
 ┃ ┣ 📜package.json
 ┃ ┗ 📜README.md
 ┣ 📜.gitignore
 ┣ 📜LICENSE >> The Apache 2.0 license
 ┣ 📜README.md >> The GitHub ReadMe written in Markdown
 ┗ 📜SECURITY.md >> The Security Policy
```