## To Do Today
- [ ] Finish a playable prototype
- [ ] Publish it on Side Quest for 15h30
- [ ] At 16h play the game of other
- [ ] At 17h Prototype post-mortem in team

## Git
- Example [2019_05_23_EloiExperimentsSideQuest](https://gitlab.com/eloistree/2019_05_23_EloiExperimentsSideQuest.git)
- Where to share your APK: [Technifutur Demo For Sidequest](https://gitlab.com/eloistree/technifuturdemoforsidequest.git)
  - Find information [here](https://github.com/EloiStree/CodeAndQuestsEveryDay/issues/381)
- Repo of EloiExperiments: https://gitlab.com/eloistree/2019_05_23_EloiExperimentsSideQuest/raw/master/
## Publish
- Store
  - [Itch.io](https://itch.io/)
    - [Dashboard](https://itch.io/game/new)
  - [Google Play](https://play.google.com/)
    - [Dashboard](https://play.google.com/apps/publish/)
    - Tutorials
      - https://youtu.be/I1K6q3SItiA
  - [Side Quest](https://github.com/the-expanse/SideQuest/releases)
    - [How to publish](https://github.com/EloiStree/CodeAndQuestsEveryDay/issues/381)
  - [Oculus Store](https://www.oculus.com/)
    - [Dashboard](https://dashboard.oculus.com/my-apps/)
    - [How to publish](https://github.com/EloiStree/CodeAndQuestsEveryDay/issues/49)
- Set the quest as Developer mode
- [Sideload with ADB](https://github.com/EloiStree/CodeAndQuestsEveryDay/issues/10)
- [How to record video](https://github.com/EloiStree/CodeAndQuestsEveryDay/issues/25)
## How to publish on Side Quest
 [Info](https://github.com/EloiStree/CodeAndQuestsEveryDay/issues/381)  
 

# Next
- Interface vs Inheritance vs Modular Inheritance
- Tag vs Layer vs TagScript

## reminder
- [Layer belong to layer mask](https://answers.unity.com/questions/50279/check-if-layer-is-in-layermask.html)
  - layermask == (layermask | (1 << layer))
``` cs
//https://answers.unity.com/questions/50279/check-if-layer-is-in-layermask.html
    public static bool IsInLayerMask(int layer, LayerMask layermask)
    {
        return layermask == (layermask | (1 << layer));
    }

```