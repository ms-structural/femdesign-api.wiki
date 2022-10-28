# Branches

* [Master branch](#master-branch)
   * [Milestone branch](#milestone-branch)
      * [Issue branch](#issue-branch)

## Master branch
Master branch should only be merged into, never committed to directly. 

## Milestone branch
When starting work on a new milestone a new branch should be created from master for this specific milestone. Then name should be relatable to the milestone such that other contributors can identify it. When the milestone is finished and tested the master branch can be rebased (https://github.com/strusoft/femdesign-api/issues/378) and the milestone branch can be deleted.

## Issue branch
When starting work on a specific issue in this milestone a new branch should be created for the specific issue. The name of the branch should be relatable to the issue by adding issue number and maybe a short description. When the issue is closed and tested the issue branch can be merged into the milestone branch and the issue branch can be deleted.

# Grasshopper
## Updating existing components
Updating existing Grasshopper components can be tricky - if not done properly even small changes will break component graphs that users have invested a lot of time creating. 

If your updates might break existing component graphs follow these steps:
- Mark old component with postfix OBSOLETE in class name and file name.
- Hide old component with public override GH_Exposure Exposure => GH_Exposure.hidden;
- Create a new Component with a new Guid and the new input/output parameters

## Removing obsolete components
When updating the major version all obsolete components should be removed.
