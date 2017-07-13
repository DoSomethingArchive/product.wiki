Redirects for DoSomething.org can be made here: [Nightwing](redirect.dosomething.org/redirects)

# Setting Up a Redirect
1. Get access from Katie or someone else on the Tech Team
2. Login
3. After logging in, you will be looking at a list of redirects that are in place
4. Scroll to the bottom to Create a Redirect
5. Click Create a Redirect
6. **Path:**This refers to text after the / in the vanity URL. For example, if you wanted to create DoSomething.org/hello the "Path" would be /hello here. 
* * NOTE: Paths are case sensitive so you should probably do /hello and /Hello and any other variations that you think a user might type into the address bar.
7. **Target URL:** This refers to the URL that you want the user to land on after they click on the vanity URL. For example, if you wanted DoSomething.org/hello to direct users to https://www.dosomething.org/us/campaigns/sincerely-us you would put that in the Target URL field.
* * NOTE: If you wanted tracking through UTMs, you would need your Target URL to have the UTMs. So, if you wanted /hello to be tracked as ?source=fastweb&utm_source=partner&utm_medium=scholarship_listing&utm_campaign=fastweb you need to have the Target URL have that on it so that when someone clicks /hello or /Hello, they land on the correct URL with the UTMs.

** NOTE: Check to make sure a vanity URL doesn't exist already! If it does, you'll be overriding an existing redirect. If that vanity URL already exists, check in the #campaigns-team room to see if that previous vanity URL is needed or if folks would still be hitting that URL. If there might be people going to that URL, you'll need to get a new vanity URL.

8. **Response Type:** Generally, you should only be doing 301 Permanent redirects. If you want to do a temporary redirect, please consult someone on the Product Team.
9. Click Add Redirect

# Editing or Destroying a Redirect
1. Find the redirect you set up from the [overview page](http://redirect.dosomething.org/redirects)
2. Click into it (the blue link)
3. You can either Edit or Destroy the redirect. Destroy is deleting. 
4. You can only edit the Target URL, so if you need to edit the Path (Vanity URL), you should just destroy the redirect and create a new one.
