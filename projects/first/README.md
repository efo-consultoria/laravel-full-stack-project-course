# First Project

- START: MONDAY - 18/05/2026 (You may start before)
- DEADLINE: FRIDAY AT 23:59

## Preparations

- Create the public Github repo
- Create the project using the Laravel installer
- The software must use a local sqlite database to store the managed entries
- Use Eloquent Models, Factory, the default Database Seeder and a Controller;

## Restrictions

- **DO NOT USE ANY STARTER KITS**
- NO custom Javascript or CSS is required
- Use REST pattern routing (research it)
- Use the MVC pattern
- Create exacly 4 view files (blade views) named {index, create, edit, view}.blade.php
- The Controller must have 7 methods (index, view, store, create, edit, update, destroy)
- Use FormRequest files for validation (see Laravel docs)
- NO Docker containers are needed
- USE the RDUC (Read, Delete, Update, Create) method
- DO NOT use *Soft Delete* (that comes later)
- You may use Blade Layouts and Components if you wish, but is not required

## Features

The software must provide 4 (main) routes to the user. Other routes may be registered to comply with the REST pattern.  

These routes will be used to manage entries of *Pessoa* instances. These instances must present the following "fields" with restrictions between parenthesis:

- Nome (required, string, max 256 chars);
- Data de Nascimento (optional, data, max date: current date 'today');
- Código (optional, non-negative integer, min 1, max 25000);

Other fields may be created to help managing said instances, like *id*.

### Routes

The following sub-sections present the definition of how each route must operate. All have the HTTP verb and path (URI) that must be used.

#### Index

GET /pessoas

List entries in table-like manner. It must show 4 columns:

1. Código
2. Nome
3. Data de Nascimento
    1. The values in the lines of this colum must follow the date format (DD/MM/YYYY)
4. Ação
    1. Each entry must have a button written DELETE
    2. When clicked, the entry must be removed from the database, and the current view must be updated.

Here is a "inspiration":

![index inspiration](./index-table.png)


#### View

GET /pessoas/{id}

Show the information of a single entry using the *{id}* value to search the entry. The values must be inside input fields that are **readonly**. 

The fields to be shown are: 

1. Código
2. Nome
3. Data de Nascimento
    1. The values in the lines of this input must follow the date format (DD/MM/YYYY)


An example of route would be */pessoas/23*.

There must be 3 buttoms in this screen:

1. DELETE: When clicked, the entry must be removed from the database and a redirection to */pessoas* must be made.

2. Edit: When clicked, a redirection to */pessoas/{id}/edit* must be made.

3. Index: When clicked, a redirection to */pessoas/* must be made.

Here is a "inspiration":

![index inspiration](./view-form.png)

#### Edit

GET /pessoas/{id}/edit

A more traditional web form used to change the values of the registry, referenced by {id}. 

Use the same layout (and fields) of the View route. The fields must be editable.

Show the information of a single entry using the *{id}* value to search the entry.

An example of route would be */pessoas/23/edit*.

There must be 3 buttoms in this screen:

1. Create: When clicked, a redirection to */pessoas/create* must be made.

2. Update: When clicked, the form must be **submitted**, the fields **validated** and the changes saved in the database if the validation passes. If not, error messages explaing which values are incorrect muse be shown.

3. Index: When clicked, a redirection to */pessoas/* must be made.

The validation must follow the rules listed [here](#features).

#### Store

GET /pessoas/create

A more traditional web form used to change the values of the registry, referenced by {id}. 

Use the same layout (and fields) of the Edit route. The fields must be editable.

There must be 3 buttoms in this screen:

1. Clear: When clicked, all fields must be clared (Hint: a redirection to */pessoas/create* solves it all).

2. Store: When clicked, the form must be **submitted**, the fields **validated** and the changes saved in the database if the validation passes. If not, error messages explaing which values are incorrect muse be shown.

3. Index: When clicked, a redirection to */pessoas/* must be made.

The validation must follow the rules listed [here](#features).

