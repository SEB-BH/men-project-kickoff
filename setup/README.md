<h1>
  <span class="headline">MEN Project Kickoff: Idea & Data Brainstorming</span>
  <span class="subhead">Setup</span>
</h1>

**Learning objective:** By the end of this lab, you will have a project idea and a completed brainstorming worksheet saved in your GitHub repository.

## 1. Create a GitHub repository

- Sign in to [GitHub](https://github.com/).
- Create a new repository called `men-project-planning`.
- Select the option to add a README file.
- Create the repository.

> 💡 This repository is for planning. You do not need to install anything or start coding today.

## 2. Copy the worksheet

- Open the `README.md` file in your new repository.
- Click the pencil icon to edit it.
- Delete the existing text.
- Copy the entire Markdown template below and paste it into your README.
- Answer the questions in the worksheet. Use simple sentences and bullet points.

Need an example? See [Open House](../example-open-house/README.md) or [Job Application Tracker](../example-job-tracker/README.md).

## Markdown template

Copy everything inside this code block (not the code block markers).

```markdown
# MEN Project Kickoff: Idea & Data Brainstorming

**Estimated time:** 25–35 minutes

## Introduction

It's almost time to build your own full-stack MEN application!

Before we start coding, let's spend some time thinking about what we want to build, who will use it, and what information our application needs to store.

This is a brainstorming exercise. Your answers do not need to be perfect, and you can change your mind during our project planning session.

## Project Requirements

Your application must:

- Use the MEN stack (MongoDB, Express and Node.js) with EJS.
- Start with our `men-auth-template`.
- Include a total of three schemas, including the existing User schema. One of your additional schemas may be embedded.
- Have a relationship between at least one of your additional schemas and the User schema.
- Include full CRUD functionality for at least one of your additional models.
- Perform at least one meaningful database operation involving your other schema. If it is embedded, you can save or read it through its parent model.
- Use the `isSignedIn` middleware to protect routes that require authentication.
- Have a styled, consistent visual theme.

You do not need to write any application code for this exercise.

## 1. Brainstorm Project Ideas

Think about your interests, hobbies, everyday problems, or applications that could be useful to a business or community.

Here are some ideas to get you started, along with examples of information you might store:

- **Job Application Tracker:** Applications and interviews
- **Study Planner:** Courses and study sessions
- **Restaurant Discovery:** Restaurants and reviews
- **Community Events Platform:** Events and registrations
- **Recipe Sharing Platform:** Recipes and ingredients
- **Book Club Platform:** Books and discussions
- **Maintenance Request Portal:** Maintenance requests and comments
- **Travel Planner:** Trips and destinations
- **Freelance Project Manager:** Projects and tasks
- **Fitness Tracker:** Workouts and exercises
- **Small Business Inventory System:** Products and stock movements

Remember that every idea will also include the existing User schema.

Come up with three potential project ideas:

- Idea 1:
- Idea 2:
- Idea 3:

## 2. Choose a Project

**What is your application about?**


**Who would use your application?**


**What problem does your application solve, or what does it help users accomplish?**


**What are three things users should be able to do in your application?**

-
-
-

## 3. Brainstorm Your Data

Think about what your application needs to remember, even after a user closes their browser or signs out.

For example, a maintenance request application might need to remember:

- The title of the request
- A description of the problem
- The location
- When the request was submitted
- Whether the problem has been resolved
- The user who submitted the request

Eventually, these pieces of information will become fields in our database schemas.

### Choosing Data Types

As you brainstorm, consider what type of information each field will store.

- **String:** Text, such as a title, description, address or image URL.
- **Number:** A price, quantity, rating or stock count.
- **Boolean:** Information that has two possible states, such as whether a task is completed (true or false).
- **Date:** An appointment date, deadline or submission date.
- **Array:** A list of information, such as tags, ingredients or favorite items.
- **ObjectId:** An ID that can reference another document, such as the user who created a post.
- **Embedded schema:** Information stored inside another document, such as comments inside a maintenance request.

### What about information with limited choices?

Sometimes we want a field to accept only certain values.

For example, a maintenance request might have a status of:

- Pending
- In Progress
- Resolved

Mongoose allows us to limit the accepted values of a String or Number field using something called `enum`.

You don't need to know how to write an `enum` yet. Just consider whether any of your fields should have a limited set of possible values.

### Your First Additional Schema

**What type of information will this schema represent?**


**What details do you need to store?**

Write each detail alongside its expected data type.

For example:

- title — String
- price — Number
- isAvailable — Boolean

Your fields:

-
-
-
-
-

### Your Second Additional Schema

**What type of information will this schema represent?**


**What details do you need to store?**

-
-
-
-
-

## 4. Think About Your User Schema

Our MEN Auth Template already provides a User schema that allows users to create accounts and sign in.

However, you are allowed to add additional fields to this schema to meet the needs of your application!

For example:

- A profile picture
- A display name
- A short biography
- A city
- A favorite category
- A list of saved items
- A company name

Keep the existing authentication fields and functionality intact.

**What additional information, if any, would you like to store about your users?**

-

### User Roles (Optional)

Not every user necessarily needs to have the same permissions.

For example:

- **Customer:** Can browse products and submit orders.
- **Employee:** Can update the status of orders.
- **Admin:** Can manage products and users.

Other applications might have roles such as:

- Student and instructor
- Organizer and attendee
- Client and freelancer
- Resident and maintenance staff

You are not required to implement multiple roles. Many applications work perfectly well with just one type of user.

**Would your application benefit from different user roles?**


**If yes, what would those roles be, and what could each role do?**


## 5. Think About Relationships

Think back to our Open House application.

Each listing had an `owner`, and each question had an `author`.

These relationships allowed us to identify which user a particular piece of data belonged to.

Your application must also have at least one relationship between an additional schema and the User schema.

**Which of your schemas will be related to the User schema?**


**Describe the relationship in a sentence.**

For example: Each maintenance request belongs to the user who submitted it.


## 6. Think About Functionality and Permissions

Your application must have full CRUD functionality for at least one of your additional models:

- **Create:** Add new data.
- **Read:** View existing data.
- **Update:** Change existing data.
- **Delete:** Remove existing data.

**Which model will have full CRUD functionality?**


**How will users interact with the information stored using your other schema?**

For example, users might be able to add comments to a request or view the ingredients in a recipe.


**What actions should require a user to be signed in?**


**Should users be allowed to edit or delete information created by other users?**


Remember that being signed in does not automatically give a user permission to modify someone else's data.

## 7. Choose a Visual Theme

Your application should have a consistent appearance.

Start thinking about how you would like your application to look and feel.

For example:

- Minimal and modern
- Elegant and sophisticated
- Bright and playful
- Warm and welcoming
- Professional and corporate
- Dark and futuristic

**Which style would suit your application?**


**What colors would you like to use?**


**Are there any websites or applications that inspire you?**


You do not need to create a wireframe or choose exact colors yet.

## 8. Explore Stretch Goals

A stretch goal is an optional feature that you can work on after your application's essential features are complete.

One way to add interesting functionality to your application is by using an external API.

An external API allows your application to request information or functionality from another service.

For example, instead of building your own mapping software, your application could use a maps API to display locations.

Some ideas include:

- **Maps:** Display locations or nearby places.
- **Artificial Intelligence:** Add an AI assistant or recommendation feature.
- **Recipes and Nutrition:** Search recipes or retrieve food information.
- **Weather:** Display weather forecasts.
- **Books:** Retrieve book information and covers.
- **Currency Conversion:** Convert prices between currencies.
- **Image Upload:** Use a file upload or image hosting service to allow users to upload their own images.

You don't need to know how these services work yet. Keep in mind that some public APIs require an account, an API key or payment.

**Are there any additional features or APIs you would be interested in exploring?**

-
-

**How would these features benefit your application's users?**


## 9. Start Thinking About User Stories

A user story describes something a user wants to accomplish.

We normally write user stories using this format:

As a [type of user], I want to [perform an action], so that [reason].

For example:

- As a resident, I want to submit a maintenance request so that I can report a problem in my apartment.
- As a resident, I want to view my previous requests so that I can check their status.
- As a maintenance employee, I want to update the status of a request so that the resident knows when the problem has been resolved.

Write three possible user stories for your application.

If you are considering multiple user roles, remember to think about each type of user.

1.
2.
3.

## Before Our Project Planning Session

Make sure you have:

- [ ] Chosen a project idea.
- [ ] Identified your target users.
- [ ] Identified your two additional schemas and their potential fields.
- [ ] Considered whether to customize the User schema.
- [ ] Identified a relationship with the User schema.
- [ ] Identified which model will have full CRUD functionality.
- [ ] Decided how your other schema will be used.
- [ ] Considered a visual theme.
- [ ] Brainstormed potential stretch goals (or decided you do not need any).
- [ ] Written three potential user stories.

Bring your completed worksheet to class. We will use it to help us create our ERDs, product backlog and wireframes!
```

## 3. Save your work

- Use the Preview tab to check your Markdown.
- Click **Commit changes** and save your completed README to your repository.
- Open your repository and check that your answers appear on the page.

Bring the link to your GitHub repository to our next project planning session.
