# User Guide

> **Alan's To Do List** — everything you need to know to use the app.

---

## Contents

1. [Getting Started](#getting-started) — create your account and sign in
2. [Managing Your To-Do Lists](#managing-your-to-do-lists) — create, edit, save, and delete lists
3. [Dark Mode](#dark-mode) — switch between light and dark themes
4. [Signing Out & Your Privacy](#signing-out--your-privacy) — end your session and understand your data

---

## Getting Started

### Creating your account

Before you can use the app, you need a free account. It takes less than a minute.

1. Open the app in your browser. If you are not signed in, you are taken straight to the Sign In page.
2. Click **"Create an account"** to go to the registration page (`/register`).
3. Enter a username (at least 2 characters), your email address, and a password (at least 8 characters).
4. Retype your password in the **"Confirm password"** field.
5. Click **Create account** — you are taken to the Sign In page.

> **Note:** Your email and username must be unique. If an account with that email or username already exists, you will see a clear error message — simply try a different one.

### Signing in

1. Go to the Sign In page (`/login`).
2. Enter your email address and password.
3. Click **Sign in** — you are taken straight to your to-do lists.

> **Security note:** For your protection, the sign-in form gives the same error message whether the email does not exist or the password is wrong. This prevents others from finding out which email addresses have accounts.

---

## Managing Your To-Do Lists

### Your lists panel

After signing in you see the main app page. If this is your first visit, a default list called **"To Do List"** is created for you automatically — you can start typing straight away.

### Creating a new list

1. Click the **"Add new list"** button at the top of the page.
2. A new list panel appears, already expanded and focused.
3. Type your content in the rich-text area. Use the toolbar for **bold**, *italic*, bullet points, and more.
4. Optionally type a title in the panel's name field (defaults to "To Do List").
5. Click **Save** to store your list.

### Editing and saving a list

1. Click the list title (the accordion header) to expand the list if it is collapsed.
2. Edit the content in the text area.
3. Click **Save**. The button briefly shows **"Saved ✓"** to confirm your changes are stored.
4. Click **Cancel** to close the panel without saving any changes.

### Deleting a list

1. Expand the list you want to remove.
2. Click the **Delete** button.
3. Confirm the action — the list is permanently removed.

> **Privacy:** Your to-do lists are completely private — only you can see them. Other users cannot access, view, or edit your lists under any circumstances.

---

## Dark Mode

### What is dark mode?

Dark mode switches the app to a dark background with light text — easier on the eyes in low-light environments and popular for reducing eye strain during long sessions.

### Enabling or disabling dark mode

1. Look for the **"Dark mode"** toggle in the top-right area of the header (only visible when signed in).
2. Click the toggle once to switch to dark mode — the entire app changes instantly.
3. Click it again to return to light mode.

### Your preference is saved automatically

Your dark mode choice is saved to your account. This means:

- Refreshing the page restores your saved theme — no need to toggle again.
- Signing out and back in also re-applies your saved preference.
- Your preference is tied to your account, not to a specific browser or device.

> **Accessibility:** The toggle has an `aria-label` for screen readers and can be activated using the keyboard (Tab to focus, Space to toggle).

---

## Signing Out & Your Privacy

### Signing out

Always sign out when you are finished — especially on shared or public computers.

1. Click the **"Sign out"** button in the page header.
2. Your session ends immediately and you are taken to the Sign In page.
3. The app cannot be accessed again without signing in.

### How your data is stored

- Your password is never stored in plain text — it is hashed using **bcrypt** before saving to the database.
- Your login session is held in a secure **httpOnly cookie** that cannot be read by JavaScript, protecting you from certain attack types.
- Your to-do list content is saved in a **PostgreSQL database**, associated only with your account.
- Your dark mode preference is stored **per account** in the database.
- **No tracking, analytics, or advertising data is collected.**

### Account security tips

- Use a strong, unique password (at least 8 characters — longer is better).
- Always sign out on shared or public devices.
- Your to-do lists are completely private — other users cannot see or edit them.
