After you have exported a scene from Spoke (as described in the [Getting Started guide](https://github.com/MozillaReality/Spoke/wiki/Getting-Started)) you'll probably want to show it off to your friends in Hubs. This guide will show you how to host your environment on GitHub Pages and load it into Mozilla Hubs.

1. Open your terminal and navigate to your project directory:
    ```
    cd path/to/my/project
    ```
2. Initialize a git repo in the directory:
    ```
    git init .
    ```
3. Create a repository on github:
   
    https://github.com/new
4. Add your repository as a git remote. This command is also listed on your repository page.
    ```
    git remote add origin https://github.com/<username>/<repositoryname>.git
    ```
5. Stage all your changes:
    ```
    git add .
    ```
6. Commit your changes:
   ```
   git commit -m "Initial Commit!"
   ```
7. Push your changes:
    ```
    git push -u origin master
    ```
8. At this point your environment will be uploaded to GitHub but not hosted on GitHub pages. To enable GitHub pages for your repository go to the settings tab of your repository.
9. Then under the GitHub Pages section select the master branch as the source and click save.
10. Your environment files should now be accessible to the rest of the web at the url provided in the GitHub Pages section.
    Example:
    ```
    https://<username>.github.io/<repositoryname>/
    ```
11. To use your scene as a custom environment in Hubs find the path to your exported scene's `.gltf` file and append it to the end of your GitHub Pages url. This is the url that Hubs expects when creating a room.
    Example:
    ```
    https://<username>.github.io/<repositoryname>/export/Scene.gltf
    ```
12. Go to https://hubs.mozilla.com click the `options` button in the create room dialog and enter your environment url.

That's it! You can now share the link to your room and invite your friends to your personalized space.

If you want to make changes to your scene and upload again follow steps 5-7.
  
