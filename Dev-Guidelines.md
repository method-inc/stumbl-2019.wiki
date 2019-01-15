## Tech Stack

- Front-End
  - Vue.js
  - Typescript
  - `DECIDE:` CSS Preprocessor [CSS, LESS, SCSS, Sass, Stylus]
  - `DECIDE:` Testing Framework [Jest, Mocha]
- Back-End
  - Golang
  - `DECIDE:` [GraphQL, GRPC, JSONApi]

## Environments

- Mobile First
- `DECIDE:` Browsers [All, Chrome, Safari, Firefox]

## Branching Strategy - Git Flow

[Git Flow](https://danielkummer.github.io/git-flow-cheatsheet/) keeps branches organized with the following 5 branches/prefixes:

* `master` <- (releases get pushed here)
* `develop` <- (feature branches get pushed here)
* `release/*`
* `feature/*` <- (most work is here)
* `hotfix/*` <- (production bugfixes)

In short, most work will be on a `feature/` branch, which comes off of `develop`.  For example, `feature/11-custom-map-points`, where `11` indicates the issue number, followed by a short description.