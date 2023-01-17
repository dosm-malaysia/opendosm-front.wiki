## Getting Started

Please refer to the [README.md](https://github.com/dosm-malaysia/aksara-front) for instructions on installation & local deployment.

## Main Technologies

The following are some of the frameworks & libraries used to develop this project. They include:

* [NextJS](https://nextjs.org/)
* [React](https://reactjs.org/)
* [Chart.js](https://chartjs.org)
* [Nivo](https://nivo.rocks/)
* [Typescript](https://www.typescriptlang.org/)
* [TailwindCSS](https://tailwindcss.com/)

Other utility libraries worth mentioning include [lodash](https://lodash.com/), [luxon](https://moment.github.io/luxon/#/) & [axios](https://axios-http.com/docs/intro)

## Project Structure

The following is how the project is structured along with a short explanation of what each folder entails to get an idea how to develop within this codebase.

| Directory        | Description                                                                                                                                                                                                                            |
|------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `components`     | **Reusable** components used within the application. The 'building block' of the application.                                                                                                                                          |
| `config`         | Configuration settings for external services or similar. Often used with `process.env` as a centralized way to read environment variables.                                                                                             |
| `dashboards`     | Thematic dashboard components. Some of the dashboards are reusable, eg. dashboards with state-level scope (`crime`, `drugs`), but majority are single-use. |
| `data-catalogue` | Components that are relevant to data catalogue feature.                                                                                                                                                                                |
| `hooks`          | **Reusable** logics in the form of _hooks_                                                                                                                                                                                             |
| `lib`            | Utility folder. Contains helper functions, static constants, routes, types & schema(A more nuanced collection of utility helpers)                                                                                                  |
| `pages`          | Refer to [NextJS pages](https://nextjs.org/docs/basic-features/pages)                                                                                                                                                                  |
| `public`         | Public folder. For hosting `locales` & `static/images`                                                                                                                                                                                 |
| `script`         | Scripting folder. Store scripts for dev purposes only.                                                                                                                                                                                 |
| `styles`         | CSS folder. All CSS magic goes here.                                                                                                                                                                                                                            |


## Naming Convention

To ensure consistency in development, this codebase adopts the following naming conventions.

| Type      | Convention | Example        |
|-----------|------------|----------------|
| Component | Pascalcase | CovidDashboard |
| Function  | Camelcase  | handleAdd      |
| Variable  | Snakecase  | active_queries |
