# Getting Started

This is a guide about creating a simple yet working program with Lums.

#### Enabling Modules

The first thing you want to do when using Lums is to enable the modules you'll be using.  
Currently, there are 3 modules in Lums:
* Graphics
* Sound
* Core

You can enable these modules by calling the `enableModule` function.

For example, if you want to enable Core and Graphics:
```c++
lm::enableModule(lm::Module::Core, lm::Module::Graphics);
```

Most of the time, you will want to enable every module. You can do that by using the special value `lm::Module::All`.

#### Getting the core handle

While you can manage windows yourself if you really want to, it's significantly easier to use the `Core` class to manage both gamestates and windows. As the `lm::Core` class inherits from `lm::Singleton`, you can get an handle to it by using the `instance` method:

```c++
auto& core = lm::Core::instance();
```

#### Attach a window

A core manages a single window. But you have to provide the window first:

```c++
core.setWindow(new lm::Window(800, 600, "My First Lums Game"));
```

#### Push a gamestate

Lums resolves around gamestates. A GameState is a class inheriting from `lm::GameState`. It is basically a bunch of callbacks called by the core, as well as attributes - hence the name.

Let's create our first GameState:
```c++
class Game : public lm::GameState
{
public:
    void
    update()
    {
        
    }

    void
    render()
    {

    }

    void
    handleEvent(const lm::Event& event)
    {

    }
};
```

The methods `update`, `render` and `handleEvent` are callback that the core will call. Update is called every 120th of a second, render is called at your monitor's refresh rate, and handleEvent is called whenever an event occurs. This last callback may be called more than once per tick.

Now, all we have to do is telling the core to manage our gamestate. The core have an internal stack of state it have to manage, so we have to push our on the top.

```c++
core.push<Game>();
```

#### Starting the game

Now that we are ready to play, let's tell the core to start:

```
core.start();
```

#### A complete example

Here is a working minimal code. We added some logic to `handleEvent` so the game quits when the escape key is pressed.

```c++
#include <Lums>

class Game : public lm::GameState
{
public:
    void
    update()
    {
        
    }

    void
    render()
    {

    }

    void
    handleEvent(const lm::Event& event)
    {
        if (event.type == lm::Event::Type::KeyDown && event.key == lm::Key::Escape)
          lm::Core::instance().stop();
    }
};

int
main()
{
    lm::enableModule(lm::Module::All);
    auto& core = lm::Core::instance();
    core.setWindow(new lm::Window("My First Lums Game", 800, 600));
    core.push<Game>();
    core.start();
}
```

Compile, run, and you should see a 800x600 black window in the middle of your screen.
