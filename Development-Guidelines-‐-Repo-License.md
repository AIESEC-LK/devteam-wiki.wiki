# How to License a Project on GitHub

Licensing your project is crucial as it defines the terms under which others can use, modify, and distribute your work. Here’s a step-by-step guide on how to add a license to your GitHub project.

## 1. Choosing a License

First, you need to choose a license that suits your project. Some popular open-source licenses include:

- **MIT License**: A permissive license that is simple and easy to understand.
- **Apache License 2.0**: Similar to the MIT License but also provides an express grant of patent rights from contributors to users.
- **GNU General Public License (GPL)**: A copyleft license that requires anyone who distributes your code or a derivative work to make the source available under the same terms.

You can find more options and details on the [Choose a License](https://choosealicense.com/) website.

## 2. Adding a License to Your Project

### Via GitHub Interface

1. **Navigate to Your Repository**:
   Go to the main page of your repository on GitHub.

2. **Add a New File**:
   Click on the `Add file` button and select `Create new file`.

3. **Name the File**:
   Name the new file `LICENSE` or `LICENSE.txt`.

4. **Choose a Template**:
   On the right side, click on the `Choose a license template` button. This will bring up a list of common licenses.

5. **Select a License**:
   Choose the license that you’ve decided to use. GitHub will automatically populate the `LICENSE` file with the text of the license.

6. **Commit the File**:
   Scroll down and enter a commit message, then click `Commit new file` to add the license to your repository.

### Via Local Repository

1. **Create a LICENSE File**:
   In the root of your project directory, create a new file named `LICENSE` or `LICENSE.txt`.

2. **Add License Text**:
   Copy the text of the license you’ve chosen into the `LICENSE` file. You can get the license text from the [Choose a License](https://choosealicense.com/) website or the official site of the license.

3. **Commit and Push**:
   Open your terminal and navigate to your project directory. Run the following commands to commit the new `LICENSE` file to your repository:

   ```bash
   git add LICENSE
   git commit -m "Add LICENSE file"
   git push origin main
   ```
## 3. Verifying the License
Once you’ve added the license file, GitHub will detect it and display it in your repository’s sidebar. This allows visitors to easily see the licensing terms for your project.

Additional Resources
[GitHub Documentation on Licensing](https://docs.github.com/en/github/building-a-strong-community/adding-a-license-to-a-repository)
[Choose a License](https://choosealicense.com/)

Licensing your project properly ensures that your work is protected and that others understand how they can use it.

