# Compile time functionality:
- a main script that throws everything together; controls execution table
  - Separate layers for UI and Game
    - Each layer has sub layers. UI needs to always be on top of Game, and each main layer needs to have x layers. Each sub layer should be nameable in an enum fashion, and user creatable (as well as defaults). Each layer specification needs a number attached.
  - Events need to be dealt with here, as they can be confusing. Pass them into each called script
  - As mentioned above, all scripts need to have caller functions common among them.
    - Possibly just swipe from Unity architecture here
# Wrapper components
- Common objects
  - Camera
  - FX
  - UI Objects
  - Game Objects
  - Physics Bodies
  - Transforms like unity, give movement functionality
  - Non-physical effects objects, decals, smoke, particles, things like that.
# 'Editor' Functionality
- Easy loading objects and sprites and such
- Easy access to objects and sprites and such

# AND ABOVE ALL ELSE
## CLEAR DOCUMENTATION!!!
### Preferable to write all features in pseudo code first
#### Mark inheritance and logic flow in each component