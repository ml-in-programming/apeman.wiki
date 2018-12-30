Welcome to the apeman wiki!

### The architecture of the plugin is described here:
![architecture of the plugin](https://yuml.me/092f1ef5.png)

### Basically, plugin make the following steps:
1. Generate candidates of the given analysis scope (with CandidatesOfScope). For every method we choose some candidates and check if they are valid.
2. Calculate features of every candidate with Features and set features in candidates. 
3. Predict probability for every candidate with ModelProvider.