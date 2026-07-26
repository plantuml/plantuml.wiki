@startuml
skinparam classAttributeIconSize 0
skinparam monochrome true

title Digital Twin PID Control System - UML Class Diagram

class Simulation {
  + dt : float = 0.1
  + setpoint : float
  + run() : void
  + advance_time() : void
}

class Plant {
  + pv : float
  + update_state(u: float, dt: float) : void
}

abstract class BaseController {
  + Kp : float = 1.0
  + Ki : float = 0.1
  + Kd : float = 0.05
  + tau_filter : float = 0.02
  + output_max : float = 100.0
  + output_min : float = 0.0
  # integral_sum : float = 0.0
  # last_error : float = 0.0
  # last_derivative : float = 0.0
  + {abstract} run_simulation_step(setpoint: float, pv: float, dt: float) : float
}

class PController {
  + run_simulation_step(setpoint: float, pv: float, dt: float) : float
}
class IController {
  + run_simulation_step(setpoint: float, pv: float, dt: float) : float
}
class DController {
  + run_simulation_step(setpoint: float, pv: float, dt: float) : float
}
class PIController {
  + run_simulation_step(setpoint: float, pv: float, dt: float) : float
}
class PDController {
  + run_simulation_step(setpoint: float, pv: float, dt: float) : float
}
class IDController {
  + run_simulation_step(setpoint: float, pv: float, dt: float) : float
}
class PIDController {
  + run_simulation_step(setpoint: float, pv: float, dt: float) : float
}

' Generalization (Inheritance) Relationships
BaseController <|-- PController
BaseController <|-- IController
BaseController <|-- DController
BaseController <|-- PIController
BaseController <|-- PDController
BaseController <|-- IDController
BaseController <|-- PIDController

' Composition Relationships (Simulation owns Plant and Controller)
Simulation "1" *-- "1" Plant : updates >
Simulation "1" *-- "1" BaseController : uses >

@enduml