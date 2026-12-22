## Pre-Task Question
My guess as to why the Dev Hub and production be the same org on a real project is because you want to replicate the production environment for when you create scratch orgs or sandboxes.

## Step 1: Prepare the DevHub Org

**Guess first: why would Salesforce limit how many scratch orgs you can create in a day? Guess how many a free Developer Edition Dev Hub allows**
- My best guess would be because it is multi-tenant so resources are limited
- 3 free developer edition dev hubs?

**What is a Dev Hub, and what does it keep track of?**
- A Dev Hub allows you to create and manage scratch orgs
- It serves as the source of the scratch org

**How many scratch orgs can a Developer Edition Dev Hub have active at once, and how many can it create per day? How is “per day” counted?**
- The Developer Edition Dev Hub can have 3 active scratch orgs
- It is allocationed 6 daily scratch orgs
- It is a sliding 24-hour window so the allocations are based on the number of scratch orgs created in the preceding 24 hours

**Can you turn Dev Hub off once it’s on? What does that mean for which org you pick?**
- No, it cannot be turned off
- Not sure about the second question. I know the Dev Hub remains turned on and that the org chosen is the one the computer connects to to

**What happens to a Developer Edition org that nobody logs into for a while? How long is “a while”?**
- It is flagged for expiration and permanently deleted
- A while depends on whether it is a newer or legacy Developer Edition org
- Newer Developer Edition Orgs have an inactivity threshold of 45 days without a login
- Legacy Developer Edition Orgs have an inactivity threshold of 180 days without a login


## Step 2: Connect the CLI and set up the stage orgs and branches

**Guess first: why can’t a scratch org be your QA org? And what could go wrong if QA and production started out with different metadata?**
- A scratch org likely can't be the QA org because of limits on how long a scratch org lives?
- If QA and Prod started out with different metadata, QA would not be reliable because QA should be a simulated test enviornment which mirrors Prod

**How does the Salesforce CLI know which org is your default Dev Hub? What happens if you don’t set one?**
- When you run a command that requires a Dev Hub, the CLI checks for a target in this order
  1. Command line flag: --target-dev-hub <username-or-alias>
  2. Environmental variable: SF_TARGET_DEV_HUB environment variable is set in your terminal or CI/CD pipeline
  3. Local project configuration: If you are inside a Salesforce DX project directory, the CLI checks local .sf/config.json file for a target-dev-hub entry.
  4. Global configuration: If no local setting exists, the CLI falls back to the machine-wide ~/.sf/config.json file for a global target-dev-hub value
- You won't be able to create scratch orgs 

**What is an alias, and why does it matter when you have several orgs connected?**
- A user defined short name assigned to a auto generated long username to make CL easier
- It can help prevent a mistake by allowing switching or choosing environments easier

**Why do stage orgs need to be Developer Edition orgs or sandboxes, and not scratch orgs?**
- Scratch orgs are temporary and will expire so Developer Edition orgs or sandboxes stay persistent

**How do you make GitHub require a pull request before anything lands on a branch?**
- You can add a ruleset which forces a PR on that branch and prevents direct pushes



## My Notes:
- I created the main branch with a ruleset to enforce a PR
- I got the developer edition org for Ridgeline Production
- I created the QA branch and UAT branch off of main
- I set up the ruleset for QA branch to enforce a PR
- How do I connect the github branch to the Salesforce Orgs?
- Can I have two existing developer edition orgs?
- I don't think I can do this step: "CLI knows your Dev Hub and both stage orgs by alias" until I have both Orgs as well as the alias set for the orgs
- Now that I think about it, I am not sure how the GitHub repo is connected to the Salesforce Orgs. Everything up until now, all I had to do was clone the repo and then I could run the start-build skill which then prompts me to sign into a DevHub