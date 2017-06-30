# Eclipse #
Files for Eclipse Mars exist in the repository. __Note however, that these files are not updated anymore and may be inaccurate.__ Upon importing a project (as a Gradle project), these files should be updated automatically by Eclipse.

Changes to Eclipse specific files should not be committed. Therefore, it is recommended that you exclude these files from showing up as changed with the following commands:
```
git update-index --skip-worktree .project
git update-index --skip-worktree .classpath 
```

# Other IDEs #
__Files specific to other IDEs (not already committed to the repository) should be added to .gitignore.__