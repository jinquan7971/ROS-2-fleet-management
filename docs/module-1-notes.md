# ROS 2 fleet management: Module 1 notes

**Topic:** fleet architecture and task dispatching (Open-RMF)
**Practice tool:** [Fleet dispatch simulator](https://claude.ai/artifact/Q8yWr653pfafAEctGZMhv2)

## The whole module in one line

You describe the job → the dispatcher announces it → each fleet offers its best robot → the best offer wins.

## Who does what

| Part | Job | Knows about |
|---|---|---|
| **Dispatcher** (`rmf_dispatcher_node`) | Runs the auction. One for the whole building. | Jobs and offers, not individual robots |
| **Fleet adapter** | Translator for one group of robots. Works out costs, makes the offer, sends the robot. | Its own robots: position, battery, queue |
| **Robot** | Drives, loads, charges, reports its state. | Itself |
| **Traffic schedule and negotiator** | Keeps robots from blocking each other. | Planned routes (Module 2) |

Key split: **the dispatcher picks the fleet, and the adapter picks the robot.** That is how different vendors' robots can share one building.

## The four steps

### 1. Request
- Say what needs doing, not which robot does it.
- Required fields: `category` and `description`. Optional: earliest start time, priority, `fleet_name` (limits who may bid).
- The job gets an ID such as `patrol.dispatch-0`, used in every later message.

### 2. Bid notice
- The dispatcher announces the job to every fleet adapter at once.
- It waits the full window (2 seconds by default), even if everyone answers early.
- Auctions run one at a time.
- An adapter that can't help may stay silent. If nobody bids, the task fails and is not retried automatically.

### 3. Costing
- The adapter plans the new job **together with all queued jobs that haven't started**, so an existing job may move to another robot.
- Fleet cost = the total, over all jobs, of how long after its earliest start each one finishes.
- Charging adds no cost of its own, but it delays every job behind it.

### 4. Award
- By default the dispatcher picks the offer with the **earliest finish time**. Alternatives: lowest total cost, or smallest cost increase.
- The award names the fleet and the task. The adapter then updates its robots' queues.
- The adapter confirms with an acknowledgement. Until then the dispatcher keeps resending, and gives up after 10 seconds.

## What decides which robot wins

Time for one robot = **waiting for its current work + charging first + doing the job**

1. **Nearest is not always best.** With robot_1 at 10% battery, it was parked beside Dock A and still came last (62 s, against 54 s for robot_2).
2. **A low battery hurts twice.** The robot loses time charging, and it then starts from the charger instead of beside the pickup.
3. **Battery works like a cliff, not a slope.** At 50%, robot_1 cost about 54 s. At 55% it could skip the charge and cost about 21 s.
4. **The test for charging first:** can it do the job, get back to its charger, and still be above the recharge threshold?
5. **The winner can be the least bad option.** robot_2 won at 46% even though it also had to charge.
6. **An idle robot is not a fault.** It may have lost narrowly, or there may be fewer jobs than robots. It is a problem only when jobs pile up on another robot at the same time.

## Assignment policies

| Policy | Picks | Watch out for |
|---|---|---|
| Nearest robot (simulator only) | Shortest drive to the pickup | Ignores battery and queue. A 10% robot wins, then runs flat during the delivery. |
| `DefaultFastest` | Earliest finish | Doesn't mind leaving a robot nearly empty, as long as it stays above the threshold |
| `BatteryAware` | Earliest finish plus a low-battery penalty | May choose a slower robot to protect battery levels |

`BatteryAware` penalty: `20x + 60x²`, where `x` is how empty the battery would be (0 = full, 1 = empty). Half empty adds 25, and 80% empty adds about 54.

## Settings to remember

These go in the fleet config file, under `rmf_fleet`:

```yaml
recharge_threshold: 0.10      # robots don't operate below this level
recharge_soc: 1.0             # charge up to this level
finishing_request: "charge"   # after the last job: park, charge or nothing
reassign_task_interval: 120   # seconds between task reshuffles
task_assignment_strategy:
  profile: "DefaultFastest"   # or BatteryAware, or Custom with your own weights
```

- **Raising `recharge_threshold`** is safer, but healthy robots start needing a charge before they can work.
- **`finishing_request: charge`** uses idle time to refill, so robots are ready for the next rush.

## Topics to watch

| Topic | Direction | Meaning |
|---|---|---|
| `/rmf_task/bid_notice` | Dispatcher → adapters | Here is a job |
| `/rmf_task/bid_response` | Adapter → dispatcher | Here is my offer |
| `/rmf_task/dispatch_request` | Dispatcher → adapters | This fleet won |
| `/rmf_task/dispatch_ack` | Adapter → dispatcher | Confirmed |
| `/fleet_states` | Adapter → everyone | Position, battery and mode of each robot |

Simulator states: `IDLE`, `MOVING`, `CHARGING`, `WAITING`, plus `OFFLINE` when a battery is flat.

To try it on a real install, with the `rmf_demos` office demo running:

```bash
ros2 topic echo /rmf_task/bid_notice
ros2 run rmf_demos_tasks dispatch_patrol -p coe lounge -n 3 --use_sim_time
```

## Where the simulator differs from real Open-RMF

- Batteries drain and charge far faster.
- New jobs go to the end of a robot's queue. The real planner can reshuffle the whole queue.
- Jobs with no bids are retried. The real dispatcher marks them as failed.
- The battery penalty is a simple straight line, not the formula above.
- Idle robots charge only when their battery is within 12 points of the threshold or below it. Real behaviour follows `finishing_request`.
- Robots settle conflicts one cell at a time instead of negotiating whole routes.

## Check yourself

**Fleet X finishes your job in 40 s but delays three other jobs. Fleet Y takes 45 s and delays none. Who wins by default?**
Fleet X, because only finish time counts by default. If the other jobs matter more, use a cost-based rule instead.

**You add a second vendor's fleet. What changes?**
You add one more fleet adapter, and each job can now get two offers. The requests and the dispatcher stay the same.

**robot_1 is at 10% and the policy is Nearest robot. What happens?**
robot_1 wins because it is closest, picks up the order, and runs flat on the way to Packing B.

## Still to do

- [ ] Beat the Challenge: 5 orders in 110 seconds with no flat batteries. Two separate things are wrong.
- [ ] Write down what fixed it:

## Sources

- [Open-RMF book: Tasks in RMF](https://osrf.github.io/ros2multirobotbook/task.html)
- [Dispatcher.cpp](https://github.com/open-rmf/rmf_ros2/blob/main/rmf_task_ros2/src/rmf_task_ros2/Dispatcher.cpp) (auction window, default rule, acknowledgements)
- [FleetUpdateHandle.cpp](https://github.com/open-rmf/rmf_ros2/blob/main/rmf_fleet_adapter/src/rmf_fleet_adapter/agv/FleetUpdateHandle.cpp) (how an adapter bids)
- [TaskPlanner.cpp](https://github.com/open-rmf/rmf_task/blob/main/rmf_task/src/rmf_task/TaskPlanner.cpp) (policies and battery penalty)
- [Office demo fleet config](https://github.com/open-rmf/rmf_demos/blob/main/rmf_demos/config/office/tinyRobot_config.yaml)
