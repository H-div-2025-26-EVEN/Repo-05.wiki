### Task 3 – Justification for the Scores Given

| Design No | Objective | Score Allocated | Justification for the Score |
|-----------|-----------|-----------------|------------------------------|
| 1 | Safety | + | Mechanical motion with minimal electrical hazards. |
| 1 | Ease of use | + | Automatic motion once cam rotates. |
| 1 | Probability | + | Cam-follower reliably converts rotary motion to oscillating motion. |
| 1 | Use of standard parts | + | Cam, follower, and shafts are commonly used machine parts. |
| 1 | Cost | 0 | Cam profile may require machining. |
| 2 | Safety | 3 | Datum (Reference). |
| 2 | Ease of use | 3 | Datum. |
| 2 | Probability | 3 | Datum. |
| 2 | Use of standard parts | 3 | Datum. |
| 2 | Cost | 3 | Datum. |
| 3 | Safety | + | Simple mechanical motion with low hazard. |
| 3 | Ease of use | 0 | Linkage automatically produces required movement. |
| 3 | Probability | 0 | Performance depends on correct link dimensions. |
| 3 | Use of standard parts | 0 | Some links may need custom fabrication. |
| 3 | Cost | 0 | Fabrication and assembly increase cost slightly. |
| 4 | Safety | + | Stable mechanism used in industrial braiding machines. |
| 4 | Ease of use | + | Continuous braiding once the system runs. |
| 4 | Probability | ++ | Proven and widely used braiding mechanism. |
| 4 | Use of standard parts | - | Horn gears are specialized components. |
| 4 | Cost | - | Complex gears increase manufacturing cost. |
| 5 | Safety | - | To produce strong and uniform braids efficiently. |
| 5 | Ease of use | ++ | To reduce manual effort by using a motor-driven mechanism. |
| 5 | Probability | - | To ensure continuous and smooth braiding operation. |
| 5 | Use of standard parts | ++ | To achieve consistent braid quality with proper yarn interlacing. |
| 5 | Cost | + | To design a compact and reliable braiding system. |


Selected Design

![WhatsApp Image 2026-03-13 at 13 47 58](https://github.com/user-attachments/assets/87608481-91ce-48fc-922f-f0df41d98bfc)


### Product Architecture  
### Activity 2.1 – Functional Clustering

| Serial No | System / Function | Description |
|-----------|------------------|-------------|
| 1 | Drive System | Provides motion to operate the machine. |
| 2 | Carrier Movement | Moves thread carriers around the braiding path. |
| 3 | Braiding Formation | The stage where threads cross and form the braid. |
| 4 | Tension Control | Keeps the thread tight and uniform during braiding. |
| 5 | Take-up Control | Regulates the tension while collecting the braid. |
| 6 | Take-up System | Pulls and collects the finished braid. |
| 7 | Structure / Frame | Holds and supports the whole machine. |`__`



### Activity 2.2 – Subsystem List

| SL. No. | Subsystem |
|--------|-----------|
| 1 | Drive System |
| 2 | Carrier Movement System |
| 3 | Braiding Formation System |



### Activity 3 – Interaction Details

#### Interaction between Subsystem 1 and Subsystem 2 (with Subsystem 3)

| Interaction Type | Subsystem 1 | Subsystem 2 | Subsystem 3 Description |
|------------------|-------------|-------------|--------------------------|
| Spatial | Spatial | Spatial | Located below braiding point |
| Data | Data | Data | Motion control for braiding |
| Material | Material | Material | Rotational motion |

---

#### Interaction between Subsystem 2 and Subsystem 1 (with Subsystem 3)

| Interaction Type | Subsystem 2 | Subsystem 1 | Subsystem 3 Description |
|------------------|-------------|-------------|--------------------------|
| Spatial | Spatial | Spatial | Surrounds braiding area |
| Data | Data | Data | Controls carrier path |
| Material | Material | Material | Carrier movement |

---

#### Interaction between Subsystem 3 and Subsystem 1 (with Subsystem 2)

| Interaction Type | Subsystem 3 | Subsystem 1 | Subsystem 2 Description |
|------------------|-------------|-------------|--------------------------|
| Spatial | Spatial | Spatial | At center of carrier movement |
| Data | Data | Data | Receives carrier movement |
| Material | Material | Material | Thread crossing |