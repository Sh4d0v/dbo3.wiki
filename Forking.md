## A fork is a copy of a repository. Forking a repository allows you to freely experiment with changes without affecting the original project.
Most commonly, forks are used to either propose changes to someone else’s project to which you do not have write access, or to use someone else’s project as a starting point for your own idea. You can fork a repository to create a copy of the repository and make changes without affecting the upstream repository.

## Propose changes to our official repository
For example, you can use forks to propose changes related to fixing a bug. Rather than just reporting an issue for a bug you have found, you may also:
<img width="578" height="316" alt="image" src="https://github.com/user-attachments/assets/7fff0947-1c89-48f0-a2b3-1e448e3a57dd" />
* Fork the official Intersect Engine repository.
* Make the fix.
* Submit a pull request to the official Intersect Engine repository.

## Forking our official repository
You might fork a project to propose changes to the upstream, or original, repository. In this case, it’s good practice to regularly sync your fork with the upstream repository.
1. On GitHub.com, navigate to the [AscensionGameDev/Intersect-Engine](https://github.com/AscensionGameDev/Intersect-Engine) repository.
2. In the top-right corner of the page, click **Fork**.
<img width="116" height="51" alt="image" src="https://github.com/user-attachments/assets/8e0ad7f2-4c50-481d-b852-124365c4a14d" />
3. Select an owner for the forked repository.
<img width="715" height="166" alt="image" src="https://github.com/user-attachments/assets/6c35f405-45fd-48d8-ac25-10dfbf70aad9" />
4. By default, forks are named the same as their parent repositories. You can change the name of the fork to distinguish it further.
<img width="769" height="145" alt="image" src="https://github.com/user-attachments/assets/e066d946-734c-45b8-af27-8c609ed1ede0" />
5. Optionally, add a description of your fork.
<img width="733" height="208" alt="image" src="https://github.com/user-attachments/assets/4129744b-df62-4df5-9fb9-aa747032e804" />
6. Choose whether to copy only the default branch or all branches to the new fork. For many forking scenarios, such as contributing to open-source projects, you only need to copy the default branch. By default, only the default branch is copied.
<img width="736" height="93" alt="image" src="https://github.com/user-attachments/assets/5e412327-0279-4107-8fed-cc20c7f35566" />
7. Click Create fork.
<img width="754" height="418" alt="image" src="https://github.com/user-attachments/assets/a8185318-1f21-4fdd-a8f9-bfdb7c82a031" />

> [!NOTE]
> If you want to copy additional branches from the parent repository, you can do so from the Branches page.

## Forking with GitHub CLI
To create a fork of a repository, use the `gh repo fork` subcommand.
```
gh repo fork repository
```
To learn more about GitHub CLI, see [“About GitHub CLI” (Github Docs)](https://docs.github.com/en/github-cli/github-cli/about-github-cli)