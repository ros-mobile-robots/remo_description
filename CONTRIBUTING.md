# Contributing to remo_description

This is the ROS 1 Noetic description package of Remo: its URDF (xacro), the sizes, masses and positions of its parts in `config/remo/`, and its Gazebo settings. Remo's launch files, controller configuration and simulation test are in the [diffbot repository](https://github.com/ros-mobile-robots/diffbot), which supports both DiffBot and Remo. The documentation is at [ros-mobile-robots.com](https://ros-mobile-robots.com).

The STL meshes aren't in this repository (see the README); the model works without them, with empty placeholders.

Ask questions and get help with your build in the diffbot repository's [Discussions](https://github.com/ros-mobile-robots/diffbot/discussions/categories/q-a), which cover both robots. Corrections and improvements to the model are welcome, as [issues](https://github.com/ros-mobile-robots/remo_description/issues) or pull requests here; a bug in Remo's ROS packages, launch files or simulation test goes to the [diffbot repository's issues](https://github.com/ros-mobile-robots/diffbot/issues). For a larger change, open an issue first.

## Set up and test

Use the [diffbot repository's dev container](https://github.com/ros-mobile-robots/diffbot/tree/noetic-devel/.devcontainer/noetic). For a new workspace, its setup clones `remo_description` to `~/catkin_ws/src/remo_description` at the version selected in [`diffbot_dev.repos`](https://github.com/ros-mobile-robots/diffbot/blob/noetic-devel/diffbot_dev.repos), not your branch. Check out your branch there and confirm the commit before building and testing:

```bash
cd ~/catkin_ws/src/remo_description
git remote add fork https://github.com/<you>/remo_description.git   # once
git fetch fork && git checkout -B <your-branch> fork/<your-branch>
git log -1 --oneline                                                 # your commit?
```

Then, in `~/catkin_ws`:

```bash
xacro src/remo_description/urdf/remo.urdf.xacro > /tmp/remo.urdf   # the model expands without errors
roslaunch remo_description view_remo.launch           # the model in RViz
catkin build && rostest diffbot_gazebo sim_drive_remo.test
```

The [simulation test](https://ros-mobile-robots.com/development/simulation-test/) drives Remo in Gazebo and checks where it went. Run it for every change to the model, and report its result in your pull request.

The diffbot repository selects Remo's model version in `diffbot_dev.repos` and `remo_robot.repos`. Merging a model change here doesn't update those pins. After tagging a release, a maintainer opens a pull request in diffbot to update both pins.

If your model change also requires changes in diffbot, such as updating Remo's navigation footprint when a base frame moves, open the matching pull request alongside your model pull request and link the two. Pin your model commit during review, then use the release tag after the model change is merged and tagged.

## Pull requests

- **One topic:** one change per pull request.
- **Branch:** `feat/…`, `fix/…`, `docs/…`, `chore/…`, `refactor/…` or `test/…`, with a short topic in kebab-case, such as `fix/wheel-radius`.
- **Pull requests are squash-merged.** Maintainers use the PR title as the commit's subject and the description as its message, so write the title as `Area: what changed`, 65 characters or fewer, and start the description with what changes and why.
- **Versions:** if your pull request changes the model, raise the package version yourself, in two files: `<version>` in `package.xml`, and a new section in [`CHANGELOG.rst`](CHANGELOG.rst) with a line per change. Raise the first number when something built on the model has to change too, such as a moved frame or a renamed link, joint or xacro argument; the second number for any other change to the model, such as a new part or a changed mass; the third for a fix that leaves the model as it is, such as the install rules. If it only changes the guides or the README, leave the version as it is. If you're unsure which number to raise, say so in the pull request, and a maintainer sets it before the merge. After the merge, a maintainer tags the merge commit with the version, for example `1.1.0`. Tags can't be moved or deleted.
- Say what you tested and on which commit. For model changes, report the xacro check and the motion from both odometry and Gazebo's true pose in the simulation test. For measured values, say how you measured them. No workflow runs in this repository, so these results are the test of your change.
- For a [new or changed xacro argument or choice](AGENTS.md#new-or-changed-xacro-arguments-and-choices), expand the model for each affected choice. Report the affected link, joint or value in the expanded URDF. If a part moves, compare its joint's `origin` with the intended position.
- End the description with `Closes #N` when your pull request resolves issue N. If the issue stays open, use `Part of #N`. Omit the line if there's no issue.
- Sign your commits with GPG: `git commit -S`.
- **Macros and configs:** a macro does one thing and has a comment block that lists exactly the parameters the macro takes. Names say what a value is, and a number in an expression whose meaning the reader can't see becomes a named property. A physical quantity in a config file has its unit and says where it comes from: measured (and how, for example the wheel diameters behind `radius`), specified, derived or chosen. A value without a unit, such as a mesh path or a colour, says what it means. Don't invent a source. Comments explain why, not what changed. [AGENTS.md](AGENTS.md#xacro-and-config-files) has the list.
- If the controller needs the same value, for example the wheel radius and separation in `diffbot_control/config/remo/geometry.yaml` in the diffbot repository, open the matching pull request there and link the two.
- **Documentation:** four kinds of change come with documentation on ros-mobile-robots.com: a new feature of the model, a change to something the site describes (for example a new xacro argument, a measured value or a contact setting), a CI change, and a change to the development setup, such as the commands above. Open a pull request in [ros-mobile-robots.github.io](https://github.com/ros-mobile-robots/ros-mobile-robots.github.io) together with this one and link the two under `## Related`. If you can't, say there what the pages need. A maintainer then takes the page over before your change is merged, with a documentation pull request or an assigned issue. [AGENTS.md](AGENTS.md#commits-and-pull-requests) links the writing rules.
- Maintainers mirror model changes to the Insiders repository, which has the meshes, with the same versions and tags.

## AI-assisted contributions

You're welcome to use AI tools. Whatever produced the change, you're its author and responsible for it:

- Understand every change and be able to explain it in review, in your own words.
- Test it as described above, and report what you actually ran. Don't claim tests that didn't run.
- Check that the xacro macros, parameters and Gazebo tags you use exist. Pull requests with invented ones are closed.
- Keep the PR description and your review replies short and specific.

You don't need to say whether you used AI. Please don't add attribution lines for AI tools to commits or pull requests, such as `Co-Authored-By:` for a tool or "Generated with …".

## License

By contributing, you agree that your contributions are licensed under this repository's [BSD 3-Clause License](LICENSE).
