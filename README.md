# Laravel Full Stack Project Course 

This course consists in creating 2 Laravel projects. These projects will enforce the basic concepts of full-stack web development.

## What you are going to do?

Every week you will attempt to fulfill these tasks:

1. Every Monday, a new project description will be added to this repository, which you will use to create a new public repository on Github (using your account);
2. Start developing the project to cover all requirements listed in the project description;
3. On Thursday, I will be conducting an inspection, on site, with you, on the current code base in order to point inaccuracies and anwser any questions you might have (TIME LIMIT 1 HOUR);
4. **DEADLINE**: 23:59 at FRIDAY. The only deliverable you will send me is the github repo public link.

## How the evaluation will work?

After you send me the link, I will run:

```
git clone {the link you sent me}
git checkout master
```

Then, I will read the instructions to run the project that are listed in the **README FILE OF THE PROJECT**. 

So you will have to add the necessary information in the README file. You can write that either in english or portugues. Formatting (like this file) is encouraged but not required, which means you should **NOT** prioritize adding headings and pretty text in your README over adding all the features described.

Assume I will be doing the evaluation in a typical linux machine with [mise](https://mise.jdx.dev) installed. I will need instructions on how to "run" the software.

Following that, I will use the software as a normal user. Soon after, I will be doing a code review.

There are 3 possible results of this evaluation:

- **Approved** ✅: no problems where found either analyzing the code base or using the software;
- **Passible** ⚠️: some minor mistakes or bad pratices where found in the code, but the features are working as expected;
- **Denied** 🙅‍♂️: Either the features are not working as expected or the code base has major issues and will a deeper rework;

If you get a *Approved* or *Passible* grade, you may start development at the next project of this course. Otherwise, the code base must be **DESTROYED** and you must start over.

In case the github project link is not sent to me at the established deadline: **YOU MUST START ALL OVER AGAIN**.

## Guidelines

- FOLLOW THE PROJECT DESCRIPTIONS
    - If you have a question, read the project description  first. If you still have the same question, read it again!
- DO NOT USE YOUTUBE
    - Most of youtube videos detailing the tools we will be using become deprecated very quickly;
- DO NOT USE AI
    - I WILL KNOW IT
- READ THE DOCS
    - If you did not understand the use of the tools by reading the docs, erase every line of code you have written (or was written for you), read the docs AGAIN and try one more time. Repeat these steps until you have successfully reached the goal of the project;
- EXTREME MEETINGS
    - Consulting with me, on site, for 1 hour, every week;

## Project baseline

All projects, as a basis, will be Laravel full stack projects using the following libraries/patterns:

1. [Laravel](https://laravel.com/docs/13.x) (obviously);
2. [Sqlite database](https://sqlite.org);
3. Blade templates;
4. [Git Flow](https://www.alura.com.br/artigos/git-flow-o-que-e-como-quando-utilizar):
    1. Master and Develop branches **MUST BE** present in every project;
    2. The evaluation of the delivered project will be conducted using the Master branch;
5. PHP 8.5.5 and Node 24.15.0 (a mise.toml file, specifying said versions, must be present in every project);

## List of projects

All project descriptions have 4 subsection detailing the generation requirements (and restrictions) to develop the current project. **READ WITH EXTREME CARE** and **FOLLOW THE INSTRUCTIONS**.

- [First Project](/projects/first/README.md)