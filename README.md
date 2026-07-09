# JavaScript Functions Demo

This project demonstrates how to organize JavaScript code by separating reusable logic into smaller functions and then combining them in a main function.

## Project Structure

```text
project-folder/
│
├── script.js
└── README.md
```

## Requirements

Before running the project, make sure you have:

* Visual Studio Code installed
* Node.js installed on your computer

To check if Node.js is installed, open a terminal and run:

```bash
node -v
```

If a version number appears (for example, `v22.0.0`), Node.js is installed.

If not, download and install it from:

https://nodejs.org

## How to Run the Program

### Step 1: Open the Project

1. Open **Visual Studio Code**.
2. Select **File → Open Folder**.
3. Open the folder that contains `script.js`.

### Step 2: Open the Terminal

From the top menu, select:

```text
Terminal → New Terminal
```

A terminal will appear at the bottom of VS Code.

### Step 3: Run the Script

In the terminal, type:

```bash
node script.js
```

Press **Enter**.

## Expected Output

You should see output similar to:

```javascript
{
  displayName: 'Ava Stone',
  location: 'London, UK',
  contact: {
    email: 'ava@example.com',
    phone: null
  },
  active: true,
  plan: 'pro'
}

Ava Stone
true

{
  email: 'ava@example.com',
  phone: null
}
```

## Functions Included

| Function                     | Description                                                         |
| ---------------------------- | ------------------------------------------------------------------- |
| `getDisplayName(user)`       | Returns the user's full name.                                       |
| `getLocation(user)`          | Returns the user's city and country.                                |
| `getContactSummary(user)`    | Returns the user's email and phone number.                          |
| `isAccountActive(user)`      | Checks whether the user's account is active.                        |
| `createProfileSummary(user)` | Combines the helper functions into a single profile summary object. |

## Sample Data

The program uses the following sample user object:

```javascript
const user = {
  id: 42,
  firstName: 'Ava',
  lastName: 'Stone',
  email: 'ava@example.com',
  phone: null,
  address: {
    city: 'London',
    country: 'UK',
  },
  account: {
    status: 'active',
    plan: 'pro',
  },
};
```

## Notes

* This project uses plain JavaScript.
* No additional libraries or packages are required.
* Make sure the terminal is opened in the same folder as `script.js` before running `node script.js`.


## Project URL
https://roadmap.sh/projects/js-user-profile-formatter