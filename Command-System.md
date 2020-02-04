The command system is a messaging system that builds a command queue that can be dispatched to entities after all commands have been issued. Commands can optionally be recorded and supports playback via the session management system. 

The command system is built around a state machine-esque abstraction called a `Routine` which consumes commands to modify its state. The `Routine` is intended as a way to encapsulate behaviour, and the command system is a way to control behaviours and record their state changes.

Both routines and commands are independent of the entity and session management systems, but the recorder depends on the session management system – at least for now.

**_Usage:_**
```C#
public class Avatar : Entity, ICommandable
{
    public override void Activate() { }
    public override void Deactivate() => session.EnqueueCommand(new Move.Command(Routine.State.End);
    
    public override void Update()
    {
        float2 inputDirection = input.direction;
        bool2 compareInput = move.input != inputDirection;
        bool validInput = math.lengthsq(inputDirection) > 0;
        
        if ((move.state == Routine.State.Running && validInput && (compareInput.x || compareInput.y)) || (move.state != Routine.State.Running && validInput))
            session.EnqueueCommand(new Move.Command(Routine.State.Begin, input.direction);
        else if (move.state == Routine.State.Running && !validInput)
            session.EnqueueCommand(new Move.Command(Routine.State.End));
        
        move.Update();
    }
    
    public void Command<T>(T command) where T : struct, IRoutineHandleable
    {
        switch(command)
        {
            case Move.Command moveCommand:
                move.Handle(moveCommand);
        }
    }
    
    private Move move { get; }
    private Input input { get; }
    
    public Avatar()
    {
        move = new Move(this);
        input = new Input();
    }
    
    public class Move : Routine<Avatar, Move.Command>
    {
        public override void Update()
        {
            if (state != State.Running)
            {
                speed *= deceleration;
                
                if (minSpeed > speed)
                    speed = 0;
                
                velocity = math.normalizeSafe(velocity) * speed;
            }
            
            client.SetPosition(client.position + velocity);
            base.Update();
        }
        
        protected override void Begin(Command command) => input = command.input;
        
        protected override void Running() => velocity = input * (speed = math.clamp(speed * acceleration, minSpeed, maxSpeed));
        
        protected override void End(Command command) => input = command.input;
        
        public float2 input { get; private set; }
        
        private float2 velocity { get; set; }
        private float speed { get; set; }
        private float acceleration = 1.1f;
        private float deceleration = 0.8f;
        private float maxSpeed = 5;
        private float minSpeed = 2;
        
        public Move(Avatar client) : base(client) { }

        public struct Command : IRoutineHandleable
        {
            public float2 input { get; }
            public State state { get; }

            public Command(State state, float2 input = default)
            {
                this.state = state;
                this.input = input;
            }
        }
    }
}
```
[Back to table of contents](https://github.com/Slaktus/Tetra/wiki)