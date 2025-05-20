This page how to apply for the default package list.  
You should read [Create your own package](https://github.com/PentagonLP/ccpt/wiki/Create-your-own-package) first.  
## Some requirements
Your package has to meet these requirements. If it doesn't, we will have to reject you. But don't worry, even if you get rejected, we will tell you exactly why for you to fix the issue, and can apply again any time.  
Here is a list of things we will check for:  
- Wether you meet the default package conventions, these can be found [here](https://github.com/PentagonLP/ccpt/wiki/Create-your-own-package#first-of-all-some-conventions),
- Wether has some features :) (Empty packages will obviously be rejected)
- Package must meet our [community guidlines](https://github.com/PentagonLP/ccpt/blob/main/CODE_OF_CONDUCT.md) (obvious as well)
- Packages with content that is questionable in terms of copyright will be rejected (also obvious)  

Ok, ok. Thats the obvious stuff. Here comes the intresting part:
- Some quality control will be done. We won't reject a package because a single feature is not working or a single bug occurs, but if the package does nothing else then flooding the console with error messages, it wouldn't quite pass.
- If a package with simular features already exists, your new package must either interduce some new features (eg. You can interduce a new library with simular methodes as an existing library, if you also interduce new methodes) or some features must work differently or even better (eg. Two reactor control programs can exist together, even if they have the same features are only diffrent in interface design)
- If you are hosting your project/package on Github, please add "ccpt" as a topic. That way, we can list all the packages on Github by going to the [topic page](https://github.com/topics/ccpt), which would be awsome!
- To be expanded
## How to apply
To apply, [create an issue using the "Apply for default package list"-template](https://github.com/PentagonLP/ccpt/issues/new?assignees=&labels=apply+for+DPL&template=apply-for-default-package-list.md&title=%5BApply+for+DPL%5D).  

*This is taken directly from said template:*  
**Name**: Name of your package  

**Description**: What does your package do what is it for? Which features does it have? Please provide a detailed description, not just one sentence :)  

**Link to "packageinfo.ccpt"-file**: URL of your "packageinfo.ccpt" file, all of that is explained [here](https://github.com/PentagonLP/ccpt/wiki/Create-your-own-package).  

**Suggested package ID**: You may suggest an ID for your package under which your package will be able to be installed. Please make sure that it isn't already taken (eg by issuing the command "ccpt info \<Your ID\>"). We can't gurantee though wether this ID will be the final one.  
