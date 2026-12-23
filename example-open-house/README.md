<h1>
  <span class="headline">MEN Project Kickoff: Idea & Data Brainstorming</span>
  <span class="subhead">Example: Open House</span>
</h1>

This is a completed example based on the application we built in class.

## 1. Brainstorm Project Ideas

- Idea 1: Property listing platform
- Idea 2: Apartment viewing scheduler
- Idea 3: Roommate finder

## 2. Choose a Project

**What is your application about?**

Open House is a platform where users can advertise properties and discover properties they are interested in.

**Who would use your application?**

Property owners, real estate agents and people looking for properties in Bahrain.

**What problem does your application solve, or what does it help users accomplish?**

It provides a central place for users to advertise properties, browse available properties and ask questions about them.

**What are three things users should be able to do in your application?**

- Create and manage their own property listings.
- Browse and favorite properties.
- Ask questions about properties.

## 3. Brainstorm Your Data

### Your First Additional Schema

**What type of information will this schema represent?**

Listing — information about a property being advertised.

**What details do you need to store?**

- streetAddress — String
- city — String
- price — Number
- size — Number
- image — String (image URL)
- owner — ObjectId (reference to a User)
- favoritedByUsers — Array of ObjectIds (references to Users)
- questions — Array of embedded Question documents

### Your Second Additional Schema

**What type of information will this schema represent?**

Question — a question that a user has asked about a property.

I think questions should be embedded inside the Listing schema because each question belongs to a specific property listing.

**What details do you need to store?**

- text — String
- author — ObjectId (reference to a User)
- createdAt — Date (when the question was posted)

## 4. Think About Your User Schema

**What additional information, if any, would you like to store about your users?**

I think the existing username and password fields are enough for the first version of Open House.

However, in the future, it might be useful to add:

- displayName — String
- profileImage — String
- bio — String

### User Roles (Optional)

**Would your application benefit from different user roles?**

Not necessarily. Every user can advertise a property or browse properties advertised by other users.

Someone advertising a property does not need a special role. We can identify them as the owner of a particular listing.

In the future, we could introduce an admin role to manage inappropriate listings or questions.

## 5. Think About Relationships

**Which of your schemas will be related to the User schema?**

Both Listing and Question.

**Describe the relationships in sentences.**

- Each listing belongs to the user who created it.
- A user can create many listings.
- A user can favorite many listings, and a listing can be favorited by many users.
- Each question belongs to the user who asked it.

## 6. Think About Functionality and Permissions

**Which model will have full CRUD functionality?**

Listing

- Create a property listing.
- View property listings.
- Update a property listing.
- Delete a property listing.

**How will users interact with the information stored using your other schema?**

Users will be able to post questions about properties and read questions posted by other users.

Questions will be saved inside their corresponding Listing documents.

**What actions should require a user to be signed in?**

- Creating listings
- Editing listings
- Deleting listings
- Adding or removing favorites
- Viewing personal favorites
- Posting questions

Visitors should be able to browse properties and read questions without signing in.

**Should users be allowed to edit or delete information created by other users?**

No. Only the owner of a listing should be able to edit or delete it.

## 7. Choose a Visual Theme

**Which style would suit your application?**

Modern, welcoming and professional.

I want property images to be the main focus of the website.

**What colors would you like to use?**

- Sage green
- Cream
- Terracotta
- Dark charcoal

**Are there any websites or applications that inspire you?**

Property Finder and Airbnb.

## 8. Explore Stretch Goals

**Are there any additional features or APIs you would be interested in exploring?**

- A maps API that displays the location of each property.
- Image upload functionality so users can upload their own property photos.
- An AI helper that helps owners write property descriptions.
- Filters that allow users to search by city, price or property size.

**How would these features benefit your application's users?**

They would help property owners create better listings and make it easier for other users to find suitable properties.

## 9. Start Thinking About User Stories

1. As a property owner, I want to create a property listing so that I can advertise my property.
2. As a property seeker, I want to favorite listings so that I can easily find properties I am interested in later.
3. As a property seeker, I want to ask questions about a listing so that I can learn more about the property.

## Before Our Project Planning Session

- [x] Chosen a project idea.
- [x] Identified my target users.
- [x] Identified my two additional schemas and their potential fields.
- [x] Considered whether to customize the User schema.
- [x] Identified a relationship with the User schema.
- [x] Identified which model will have full CRUD functionality.
- [x] Decided how my other schema will be used.
- [x] Considered a visual theme.
- [x] Brainstormed potential stretch goals.
- [x] Written three potential user stories.
