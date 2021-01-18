# Communication

- Basically, use slack
- Any question, discuss abut code should be done at GitHub issue
    - if it's hard to ask on issue, you can use slack.
- Need to report when you push ,send pull request  or merge ?
    - → No
    - I associate GitHub ans Slack
    - Whenever you did some action to GitHub,  Notification will automatically send on slack too.

# Git, Github

### Basic

- Never, ever push to directly origin/main branch!
    - this is most important
    - always push to origin/"some-your-branch" and send pull request
    - after pull request, I will review your code  and ask you to refactor or merge it.
- Never edit your code at local main branch
    - always do it at your own different branch
- Must follow Git commit cycle [GitHub commit cycle](https://www.notion.so/GitHub-commit-cycle-1168c351a54944898cf2c2980459064c)

### Comment prefix

- When you comment on commit, use prefix word

```bash
<type>[optional scope]: <description>
```

- Prefix list
    - `add:` when you added new feature, function, or files on code.
    - `update:` when you improved existing feature, code, or fix bug.
    - `delete:` when you deleted some feature, code or files on code.
    - `refactor:` when you clean your organize your code (didn't change feature).
    - `test:`  when you modify something  to check or test some behavior
    - `chore:` small change, others
- Example

    ```bash
    git commit -m "add(fetchImage): which uses API"

    git commit -m "update(calculatePlan): add parameter to func"

    git commit -m "update: bugfix for xxxxxx feature"

    git commit -m "delete: xxxx and xxxx "

    git commit -m "refactor(MianVC): "
    ```

[How are you writing a commit message?](https://dev.to/puritanic/how-are-you-writing-a-commit-message-1ih7)

### Issue

- Any question, discuss should be done at GitHub issue
    - set label as question
- If you want to create another class file, or if you want to modify other files that you don't own(other VC, extension, UIViews), please ask through issue.
- You can set your todo-list by your self.(don't need to ask)

# Xcode

### Editor

- Must comment to any block of code.
    - You don't have to comment line by line, but try to comment if there is a block of code, or some feature.
    - Only 1 line comment is ok.
    - As for function, if you use `option+command+/` , you can create nice function document.(don't have to do this)
- Keep the tab as 2 space. Why? → This is to create enough space when editing. (because when you use closure, it will be a lot of tab space == use a lot of space)
    - if you want to fix the space at once, first select all code and after that `control+i`

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/98d00aa2-552c-4fce-b031-3f1b6ec6eba1/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/98d00aa2-552c-4fce-b031-3f1b6ec6eba1/Untitled.png)

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/7ce38864-6d41-4328-bf58-29f4df2a9874/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/7ce38864-6d41-4328-bf58-29f4df2a9874/Untitled.png)

### Project files

- I created some additional extension!

---

- Whenever you use UILabel, UIButton, TableViewCell, please use from this class

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/97f74d63-5c09-4f1e-9047-5652ff434029/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/97f74d63-5c09-4f1e-9047-5652ff434029/Untitled.png)

---

- Don't create Label, Button, Cell
    - from UILabel, UIButton, TableViewCell class.
    - from basic class →

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/6a310e0b-c582-476d-8eda-d4ae5c33559c/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/6a310e0b-c582-476d-8eda-d4ae5c33559c/Untitled.png)

---

- What you can, can not  change after declaration
- Label
    - ✅ add text, change text
    - 🚫 change text color
    - 🚫 change any text font setting
- Button
    - ✅ add text, change text
    - ✅ change text color
    - ✅ change font size
    - 🚫 change font family
- Cell
    - ✅add any content in cell
    - ✅contentView(cell): size
    - 🚫contentView :border width
    - 🚫contentView: shadow
    - 🚫background color