# Mongoose Notes

![mongoose notes overview](screenshot.png)

A beginner-friendly, hands-on course for learning Mongoose with Node.js and MongoDB. It starts with the schema/model/document basics and progresses through queries, validation, relationships, middleware, performance, transactions, security, deployment, and a complete API capstone.

Every lesson contains explanations, runnable or adaptable examples, exercises with answers, and a challenge with a solution. Examples use modern Mongoose APIs; always check the documentation matching the version installed in your project.

## Who this course is for

This course is for learners who know basic JavaScript and want to use MongoDB from Node.js. Prior database experience is helpful but not required. The first lessons introduce core database vocabulary and setup.

## Before you begin

- Install a supported Node.js version and npm.
- Have access to a local MongoDB instance or a development database.
- Create a project and install Mongoose with `npm install mongoose`.
- Keep connection URIs and credentials in environment variables. Never commit secrets.

## How to study

1. Start with Lesson 001 and work through the lessons in order.
2. Type the examples into a small project instead of only reading them.
3. Attempt each exercise before checking its answer, then complete the challenge.
4. Use a separate development/test database; do not run practice cleanup against production.
5. Add runtime validation and authorization to application inputs. Mongoose schemas do not replace either.
6. Check the official docs for the exact Mongoose and MongoDB versions you use.

## Lessons

- [Lesson 001: Lesson 001: Mongoose and MongoDB Basics](lessons/001-mongoose-and-mongodb-basics.md)
- [Lesson 002: Lesson 002: Installation and Project Setup](lessons/002-installation-and-project-setup.md)
- [Lesson 003: Lesson 003: Connect to MongoDB](lessons/003-connect-to-mongodb.md)
- [Lesson 004: Lesson 004: Schemas and Schema Types](lessons/004-schemas-and-schema-types.md)
- [Lesson 005: Lesson 005: Models and Collections](lessons/005-models-and-collections.md)
- [Lesson 006: Lesson 006: Create, Read, Update, and Delete](lessons/006-create-read-update-delete.md)
- [Lesson 007: Lesson 007: Querying and Filters](lessons/007-querying-and-filters.md)
- [Lesson 008: Lesson 008: Query Options, Sorting, and Pagination](lessons/008-query-options-sorting-and-pagination.md)
- [Lesson 009: Lesson 009: Validation and Custom Validators](lessons/009-validation-and-custom-validators.md)
- [Lesson 010: Lesson 010: Defaults and Schema Options](lessons/010-defaults-and-schema-options.md)
- [Lesson 011: Lesson 011: Subdocuments and Nested Data](lessons/011-subdocuments-and-nested-data.md)
- [Lesson 012: Lesson 012: Arrays, Maps, and Mixed Types](lessons/012-arrays-maps-and-mixed-types.md)
- [Lesson 013: Lesson 013: References and Populate](lessons/013-references-and-populate.md)
- [Lesson 014: Lesson 014: Virtuals and Derived Values](lessons/014-virtuals-and-derived-values.md)
- [Lesson 015: Lesson 015: Middleware and Hooks](lessons/015-middleware-hooks.md)
- [Lesson 016: Lesson 016: Instance and Static Methods](lessons/016-instance-and-static-methods.md)
- [Lesson 017: Lesson 017: Indexes and Unique Constraints](lessons/017-indexes-and-unique-constraints.md)
- [Lesson 018: Lesson 018: Aggregation Pipelines](lessons/018-aggregation-pipelines.md)
- [Lesson 019: Lesson 019: Lean Queries and Performance](lessons/019-lean-queries-and-performance.md)
- [Lesson 020: Lesson 020: Transactions and Sessions](lessons/020-transactions-and-sessions.md)
- [Lesson 021: Lesson 021: Errors and Duplicate Key Handling](lessons/021-errors-and-duplicate-key-handling.md)
- [Lesson 022: Lesson 022: Timestamps, Versioning, and Concurrency](lessons/022-timestamps-versioning-and-concurrency.md)
- [Lesson 023: Lesson 023: Discriminators and Model Inheritance](lessons/023-discriminators-and-model-inheritance.md)
- [Lesson 024: Lesson 024: Plugins and Reusable Schema Logic](lessons/024-plugins-and-reusable-schema-logic.md)
- [Lesson 025: Lesson 025: Express API Integration](lessons/025-express-api-integration.md)
- [Lesson 026: Lesson 026: TypeScript with Mongoose](lessons/026-typescript-with-mongoose.md)
- [Lesson 027: Lesson 027: Testing Mongoose Applications](lessons/027-testing-mongoose-applications.md)
- [Lesson 028: Lesson 028: Security and Safe Data Handling](lessons/028-security-and-safe-data-handling.md)
- [Lesson 029: Lesson 029: Connection Pooling and Reliability](lessons/029-connection-pooling-and-reliability.md)
- [Lesson 030: Lesson 030: Data Modeling and Schema Design](lessons/030-data-modeling-and-schema-design.md)
- [Lesson 031: Lesson 031: Migrations and Data Changes](lessons/031-migrations-and-data-changes.md)
- [Lesson 032: Lesson 032: Debugging and Observability](lessons/032-debugging-and-observability.md)
- [Lesson 033: Lesson 033: Deployment and Environment Configuration](lessons/033-deployment-and-environment-configuration.md)
- [Lesson 034: Lesson 034: Capstone Project — Build a Notes API](lessons/034-capstone-project.md)
- [Lesson 035: Lesson 035: Glossary and Further Learning](lessons/035-glossary-and-further-learning.md)

## Course map

- Lessons 001–008: MongoDB/Mongoose foundations, setup, schemas, models, CRUD, queries, and pagination.
- Lessons 009–016: validation, defaults, nested data, arrays/maps, references, virtuals, middleware, and methods.
- Lessons 017–024: indexes, aggregation, performance, transactions, errors, concurrency, discriminators, and plugins.
- Lessons 025–033: Express, TypeScript, testing, security, connection reliability, data modeling, migrations, debugging, and deployment.
- Lesson 034: build a notes API capstone.
- Lesson 035: glossary and continued learning.

## License

These notes are available under the MIT License. See [LICENSE](LICENSE).

## Official references

- [Mongoose Guides](https://mongoosejs.com/docs/guides.html)
- [Mongoose API](https://mongoosejs.com/docs/api/mongoose.html)
- [MongoDB Manual](https://www.mongodb.com/docs/manual/)
