# Week 01 — Weekly Task

## Requirements completed

- Created the `ros2_workspace` folder with `src`, `logs`, and `config` inside it.
- Created `README.md` in `ros2_workspace`.
- Created `setup_notes.txt` in `config`.
- Displayed the folder structure with `tree`.
- Saved the output in `workspace_structure.txt`.
- Took a screenshot of the terminal.

## Commands used

- `mkdir`: creates a new folder.
- `cd`: moves to another folder.
- `nano`: opens a file to write or edit text.
- `cat`: prints the contents of a file.
- `mv`: moves or renames a file or folder.
- `tree`: shows folders and files as a tree.
- `>`: saves the output of a command to a file.

## Results

Output of `tree ~/ros2_workspace`:

```
/home/eman/ros2_workspace
├── config
│   └── setup_notes.txt
├── logs
├── README.md
└── src

4 directories, 2 files
```

Saved in [workspace_structure.txt](workspace_structure.txt).

Contents of `~/ros2_workspace/README.md`:

```
# ROS 2 Workspace
This workspace is prepared for ROS 2 development.
- Ubuntu 24.04 LTS
- ROS 2 Jazzy Jalisco
```

Contents of `~/ros2_workspace/config/setup_notes.txt`:

```
Configuration files will be placed here.
```

Screenshot:

![tree output](screenshots/tree-output.png)

## Validation checklist

- [x] `tree` shows `src`, `logs`, `config`, `README.md`, and `setup_notes.txt` inside `config`.
- [x] `cat` prints the four lines of `README.md`.
- [x] `cat` prints the text of `setup_notes.txt`.
- [x] `workspace_structure.txt` has the same tree.
- [x] The screenshot shows the tree command, run from the home directory as `tree ros2_workspace`, and its output.
- [x] The repository is public and has the `week-01` folder with all files.
- [x] The main `README.md` has my name, the course title, a description, and a link to `week-01`.
- [x] No file or screenshot contains a password or a token.
- [ ] The `week-01` link opens in a private window.
- [ ] I submitted the link on Google Classroom.
