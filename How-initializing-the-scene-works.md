# Scene builders and scene descriptions

At the point of writing, the main renderable scene code was taking 641 lines. The code that initializes the scene was taking 1948 lines. It's too much for the code that only gets called once during startup and is not needed anymore after that. Another thing is that initialization needs temporary data to proceed (for example, intermediate buffers). For this reason, the scene initialization code is moved to separate *scene builder* classes.

Each renderable scene class has a corresponding scene builder class. I.e. there's `BaseRenderableSceneBuilder` for `BaseRenderableScene`, `ModernRenderableSceneBuilder` for `ModernRenderableScene`, and two scene builders for API-specific scenes. Each scene class has its builder as `friend`. This allows for a good API design where only the builder can change the private data of the scene.

The scene builder instance gets created when there's a need to (re)initialize the scene. It takes a reference to the scene being initialized, and after constructing its `Build()` method gets called. This method initializes everything in the scene. After that, the builder can be safely deleted with all its temporary data.