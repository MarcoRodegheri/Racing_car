# Tarmo5 — 3D Printed RC Car

By [Marco Antônio De Carli Rodegheri](https://github.com/MarcoRodegheri) | LSA - Autonomous Systems Laboratory (Laboratório de Sistemas Autônomos) at PUCRS

![Assembled Tarmo5](images/tarmo5.jpg)

This project aims to unify and improve the **3D Printed RC Car Tarmo5**, originally made by **Engineering Nonsense**: a 3D printed RC car that can go over 60 km/h, designed to be printed in PLA and TPU.

I researched and found improvements, such as reinforced parts, that other creators made for the Tarmo5, brought everything together into a single project, and also made some improvements of my own.

## Table of Contents

- [About the project](#about-the-project)
- [Redesigned parts](#redesigned-parts)
- [Assembly tips](#assembly-tips)
- [How to use - LSA](#how-to-use---lsa)
- [Future ideas](#future-ideas)
- [Credits and other creators' projects](#credits-and-other-creators-projects)
- [Personal notes](#personal-notes)
- [Acknowledgments](#acknowledgments)

---

## About the project

I used the [Engineering Nonsense project](https://www.printables.com/model/348623-3d-printed-rc-car-tarmo5/files) as a base, along with his [tutorial videos](https://www.youtube.com/watch?v=cUGfVkaP9bc&list=PLaiGNg1YBwrozUtk9eJII2MJNWrulZJaS) for the assembly. The author also has a [spreadsheet with the required mechanical and electronic parts](https://docs.google.com/spreadsheets/d/1FiaM-m8IiTzrS4ObYQ_3iOpfYhyfHyuPomcQWNm2htU/edit?gid=0#gid=0).

To help with the assembly, I made a spreadsheet that unifies and organizes all the required parts: printed, mechanical and electronic. The idea is for it to be your guide throughout the project. Also, to make downloading the 3D parts easier, I created a folder with all the required parts, so you don't have to search through different creators.

The tutorial is divided into parts, so I followed the same idea in the spreadsheet and in the 3D parts folder: each part contains what is needed for that stage of the project.

### Spreadsheet

The spreadsheet is organized into the following columns:

| Column | Description |
|---|---|
| **Tutorial Part** | Identifies each part according to the assembly tutorial. **P18** has no tutorial, since the body shell is not original and is completely optional (looking at other creators' projects can help). |
| **#** | Identifies each piece within each part. |
| **Parts** | Name of the piece/component. Some 3D parts have somewhat odd names because I kept the names used by the other creators, which makes them easier to find if you need to search for the part. |
| **Type** | Type of part: 3D printed, mechanical or electronic. |
| **3D part** | Whether the part is *original* (made by the creator), *reinforced* (improved by another creator) or *redesigned* (redesigned by me). |
| **Missing** | To mark each part that still needs to be printed/bought. |
| **Done** | To mark each part that has already been printed/bought. |
| **QTY** | Required quantity. If there is only one number (e.g. `2`), the part is only used in that part. If there are two numbers (e.g. `2 / 4`), it means: quantity used in that part / total quantity in the whole project. |
| **Ideal material** | Whether the printed part should be TPU or PLA. |
| **Link** | Link to buy the mechanical and electronic parts (same links as the creator). |

### Folder

The folder is divided into the tutorial parts and contains all the `.stl` files of the 3D printed parts needed for each part and for the whole project. The files are numbered and named according to the spreadsheet.

### Tutorial

- [Tarmo5 assembly playlist — Engineering Nonsense (YouTube)](https://www.youtube.com/watch?v=cUGfVkaP9bc&list=PLaiGNg1YBwrozUtk9eJII2MJNWrulZJaS)

---

## Redesigned parts

I redesigned some parts because I needed to adapt to the materials we had available, and also so the parts would work better.

- **FRONT WHEEL SPACER TIGHT FIT - C10:** made tighter, since they didn't grip the parts properly and left them loose.
- **PINION GEAR - C08:** now fits directly onto the motor, transmitting the torque directly. I did this because when I attached the 3D part to the motor shaft, it often slipped and the car didn't move.
- **FRONT AXLE EXTENDED - C09:** since the wheels we used were too small, the front bearing hub touched the wheel and it wouldn't spin. To fix this, I extended the front axle.
- **END CHASSIS - B06:** I increased the space around the threaded rods, because with the original dimensions I couldn't tighten the nuts properly.
- **Skull** (`Front_skull_mount_v3_M4`, `M4_screw_cap`, `Skull_front`, `Skull_front_LSA_PUCRS`, `LSA_PUCRS_logo`, `Skull_back`, `Skull_back_LSA_PUCRS`, `Top_connector` and `Side_connector`): I redesigned everything related to the body shell, since I reduced its dimensions. The parts are the same, just adapted to the new size (purely aesthetic). I also made a version of the body with the LSA logo for the lab.

---

## Assembly tips

- Improvising or working with what you have works, it depends a lot on your creativity.
- Use a drill to open up a spot where needed or to enlarge a hole if you use bigger screws.
- Use metal inserts if you need smaller screws.
- Some parts need to be held very firmly in the plastic: heating nuts and screws to slightly melt the plastic and press them in works really well.
- I used some extra nuts to properly secure screws and parts, since I had problems with parts falling off or coming loose.
- Use a **servo with metal gears**. I broke 2 plastic ones, and the steering is much better.
- If the tire you use doesn't come glued to the wheel, glue it (super glue). In my case there was so much power that the tires slipped off the wheels. Also make a vent hole in the wheel with a needle or something very small.

---

## How to use - LSA

1. Grab the lab's **FrSky** controller, labeled "RC Car" on the box, and select the **RC car** profile. It will connect to the car.
   - The **left** stick is steering and the **right** stick is the throttle (I swapped them from the usual layout because of accidents with the throttle getting stuck on full).
2. Put a battery in the car (the one I used was a **LiPo 3S 11.1V 5200mAh**), connect the power cable and turn it on with the switch on the side.
3. Have fun :)

---

## Future ideas

- Print the body shell (only the skull itself is missing). Print the 2 halves and glue them and the connectors together from the inside.
- Mount a camera on the car and do a virtual tour. Someone suggested using a Raspberry Pi for this (the body has some extra space inside to attach things).
- Adjust the steering alignment. I cut the **steering link**, which connects the servo to the wheel, in half and put a threaded rod between the two halves, because I couldn't get the car to drive 100% straight: it always pulls slightly to one side. To fix it, loosen the wheel screw and rotate the steering link. This increases or decreases the distance to the wheel, making it straighter. It would be like adjusting the toe on a real car. But it's not really a problem, it drives very well as it is.

---

## Credits and other creators' projects

This project was only possible thanks to the work of these creators. All the parts that weren't redesigned by me come from here:

- [3D Printed RC Car Tarmo5 — Engineering Nonsense](https://www.printables.com/model/348623-3d-printed-rc-car-tarmo5/files)
- [Tarmo5 Mods — Reinforce all the frequently breaking parts](https://www.printables.com/model/424220-tarmo5-mods-reinforce-all-the-frequently-breaking-/files)
- [Tarmo5 Skull Body Reinforced (without or with FPV cam)](https://www.printables.com/model/459407-tarmo5-skull-body-reinforced-without-or-with-fpv-c/files)
- [Tarmo5 Skull Body Mount](https://www.printables.com/model/387800-tarmo5-skull-body-mount/files)
- [Tarmo5 Cover Body Skull and Wing](https://www.printables.com/model/477310-tarmo5-cover-body-skull-and-wing/files)
- [Tarmo5 Ultra Beefed Up Torque Dampers](https://www.printables.com/model/965272-tarmo5-ultra-beefed-up-torque-dampers/files)

---

## Personal notes

I couldn't print the body shell because we only had ABS filament and the print kept failing.

The RC car was printed mostly in PETG, with a few parts in PLA and ABS.

This was my first project at the LSA. I had no knowledge at all about 3D printing and related things, but I learned a lot. It's a simple project, but getting it to work 100% is much harder than it looks, fixing the problems I ran into along the way. My job was to revive the car, which was broken and not working: I had to reprint 38 parts (75% of the RC car) and could only reuse 13 parts (25%). On top of that, I added and improved what is described above.

It's a lot of fun to drive the RC car once it's done! I was only able to use it inside the lab, so I couldn't measure its top speed — it's supposed to reach 64 km/h.

---

## Acknowledgments

I would like to thank **Professor Anderson Roberto Pinheiro Domingues, PhD,** for the opportunity to work at the LSA, on this project, and to grow. With this project I truly discovered which area of computing I like. Professor, you were very important to me! Thank you!

Also to the LSA team, who were with me during the project and helped me develop it.
