In the Education page inside the Community section we have setup a grid with different institutions. You can add your educational institution or edit the data of your institution if it's already in the list by following the next instructions.

## Adding your educational institution
1. [Create a fork of the website](https://docs.github.com/en/pull-requests/how-tos/work-with-forks/fork-a-repo)

2. [Clone your created fork to your computer](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository)

3. [Add upstream](https://docs.github.com/en/pull-requests/how-tos/work-with-forks/configuring-a-remote-repository-for-a-fork)

4. Create a git branch of the main branch having a descriptive branch name using: 
```
git checkout -b [branch_name]
```
We suggest to call it `new-institution-YOUR-INSTITUTION-NAME` (all lowercase).

5. Add a new folder inside `src/content/institutions` named after your institution. Make sure that it's all lowercase and use hyphen instead of spaces, i.e. `name-of-your-institution`

6. Create a new `index.json` file that includes at least the name and the following optional items: the specific department, url, a picture of its logo, the type of student body of the institution, and the location. Here's a sample of this file:
```
{
  "name": "Institution Name",
  "url": "https://institution-name.edu/",
  "logo": "logo.png",
  "studentBody": "University",
  "location": "Santiago, Chile"
}
```
Specifically, the `studentBody` key accepts the following options as values: `University`, `K-12`, `Community College`, `Nonprofit`. For `location` we suggest to go with the format `City, State` or `City, Country`.

7. In the same folder, add the corresponding logo in `.png` or `.webp` formats, make sure it's not higher than 1000 pixels in any dimension.

8. Commit the changes and [open a PR](https://docs.github.com/en/pull-requests/how-tos/create-pull-requests/creating-a-pull-request-from-a-fork).

9. Wait for someone from the Processing Foundation team reviews your PR and merges it if it passes their review.

## Editing your educational institution
1. [Create a fork of the website](https://docs.github.com/en/pull-requests/how-tos/work-with-forks/fork-a-repo)

2. [Clone your created fork to your computer](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository)

3. [Add upstream](https://docs.github.com/en/pull-requests/how-tos/work-with-forks/configuring-a-remote-repository-for-a-fork)

4. Create a git branch of the main branch having a descriptive branch name using: 
```
git checkout -b [branch_name]
```
We suggest to call it `edit-institution-YOUR-INSTITUTION-NAME` (all lowercase).

5. Go to the corresponding folder inside `src/content/institutions` named after your institution.

6. Open the `index.json` file that should include at least the name of the institution. You can edit all the fields, just make sure that at least you're providing a `name` after doing you changes as this is the only required field of all the keys. Here's a sample of how this file should look like:
```
{
  "name": "Institution Name",
  "url": "https://institution-name.edu/",
  "logo": "logo.png",
  "studentBody": "University",
  "location": "Santiago, Chile"
}
```
Specifically, the `studentBody` key accepts the following options as values: `University`, `K-12`, `Community College`, `Nonprofit`. For `location` we suggest to go with the format `City, State` or `City, Country`.

7. If you want to add or update the logo, in the same folder, add/change the corresponding logo in `.png` or `.webp` formats, make sure it's not higher than 1000 pixels in any dimension.

8. Commit the changes and [open a PR](https://docs.github.com/en/pull-requests/how-tos/create-pull-requests/creating-a-pull-request-from-a-fork).

9. Wait for someone from the Processing Foundation team reviews your PR and merges it if it passes their review.