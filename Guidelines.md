# Grasshopper
## Updating existing components
Updating existing Grasshopper components can be tricky - if not done properly even small changes will break component graphs that users have invested a lot of time creating. 

### When to be cautious?
What kind of component updates can cause existing component graphs to break?
- Move input/output parameter
- Add input/output parameter
- Remove input/output parameter

### What to do to avoid problems?
If your updates might break existing component graphs follow these steps:
- Mark old component with postfix OBSOLETE in class name and file name.
- Hide old component with public override GH_Exposure Exposure => GH_Exposure.hidden;
- Create a new Component with a new Guid and the new input/output parameters
