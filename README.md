# DASI: Digital Architecture Signage Integration 

Our vision is to provide the client with a user friendly screen management platform that provides every passerby accurate, important and eye catching information.  
Our strength is that we are a small team with diverse skills and a big ambition.

DASI was a group project for CIS 3750 (University of Guelph, fall 2018): a web
app for managing digital signage. Signed-in users create "screens" (a name, a
list of slide image URLs and a slide timing), upload images for them, preview
them as a slideshow, and edit or delete them.

## Status

Archived coursework (last commit November 2018). Not maintained or deployed.

## Repository layout

| Folder | What it is |
| --- | --- |
| `api/` | GraphQL API: Node.js, Express, `express-graphql`, Mongoose (MongoDB). Defines `User` and `Screen` types with queries and create/update/delete mutations. See `api/README.md` for example queries. |
| `web/` | Front end: React 16 (Create React App 1.x), Material-UI, Firebase Authentication for sign-up/login, `react-dropzone` for image upload. |

Image uploads are sent to a separate upload service (the `upload_hub` project),
whose URL is set in `web/src/components/Upload.js`.

## Running locally

Requirements: Node.js and npm, a MongoDB database, a Firebase project with
email/password authentication, and the upload service if you want uploads.

### API

```sh
cd api
npm install
# create api/.env with the variables below
npm start          # nodemon src/index.js
```

GraphiQL is served at `http://localhost:<PORT>/graphql`.

Environment variables (`api/.env`, gitignored):

- `DB_URL`: MongoDB connection string
- `PORT`: port for the API

### Web

```sh
cd web
npm install
# create web/.env with the variables below
npm start
```

Environment variables (`web/.env`, gitignored):

- `REACT_APP_GRAPHQL_API_URL`: URL of the API's `/graphql` endpoint
- `REACT_APP_APIKEY`, `REACT_APP_AUTHDOMAIN`, `REACT_APP_DATABASEURL`,
  `REACT_APP_PROJECTID`, `REACT_APP_STORAGEBUCKET`,
  `REACT_APP_MESSAGINGSENDERID`: Firebase web app configuration

## Tests

There are no tests. `web` has the Create React App `npm test` runner but no test
files; `api` has only the npm placeholder test script.

## *Group Members:*

### *Prayash Mishra*
> 4th Year Software Engineering student with experience working on enterprise level web applications.

### *Siddhant Koparde*
> 4th Year Software Engineering student. I have experience in building websites and mobile apps.

### *Ian Cross*
> 4th Year Computer Science student with a stats minor. I have experience with web development, a bit of machine learning, and system level applications.

### *Tyler*
> 5th Year Comp. Sci. Student. UofG TA

### *Marcus*
> 4th Year Computer Science Student with a minor in mathematics. I have experience in web development and data analysis.

### *Daniel Mil*
>3rd Year Computer Engineering Student. I have experience in team environments working on large design projects such as this one. I'm hoping to be an asset to the team by combining my software and engineering related skills. 

### *Rhys Watson*
>Third year Computer Science student at University of Guelph. Worked at BMO doing tech audits last summer. Hope to bring technical expertise and knowledge to the group.
