<!-- SECOURSES:START -->
<div align="center">

# Analysis of Algorithms 2018: C# and C++ Examples, Slides, Homework

**Algorithm course files from Toros University, spring 2018: 12 worked examples in C# and C++, slides on sorting, dynamic programming and graphs, four homework sheets.**

<a href="https://www.patreon.com/c/SECourses"><img src="https://img.shields.io/badge/Patreon-Get%20the%20files-F96854?style=for-the-badge&amp;logo=patreon&amp;logoColor=white" alt="SECourses on Patreon"></a>
<a href="https://furkangozukara.com/"><img src="https://img.shields.io/badge/Guide-furkangozukara.com-0EA5E9?style=for-the-badge&amp;logo=readthedocs&amp;logoColor=white" alt="Guide on furkangozukara.com"></a>
<a href="https://www.youtube.com/@SECourses"><img src="https://img.shields.io/badge/YouTube-SECourses-C50C0C?style=for-the-badge&amp;logo=youtube&amp;logoColor=white" alt="SECourses video tutorial on YouTube"></a>
<a href="https://discord.com/servers/software-engineering-courses-secourses-772774097734074388"><img src="https://img.shields.io/badge/Discord-Community-5865F2?style=for-the-badge&amp;logo=discord&amp;logoColor=white" alt="SECourses Discord community"></a>

</div>

> [!IMPORTANT]
> **Course materials by Dr. Furkan Gözükara.** The lectures are free to watch. More files, apps and direct support are on Patreon: **[SECourses on Patreon](https://www.patreon.com/c/SECourses)**
>
> Questions about using the materials? Ask me through [the About page of furkangozukara.com](https://furkangozukara.com/about/).

This is the 2018 class of CSE214 Analysis of Algorithms, taught by Dr. Furkan Gözükara at Toros University. It is strongest on code: next to the usual sorting algorithms you find binary search, fast powers, maximum subarray and matrix chain multiplication.

No lectures were filmed for this course. Work through a slide deck first, then run the matching example with a debugger and count the steps yourself.

## What you get

- Seven sorting algorithms in C#, including radix, bucket and counting sort
- Divide and conquer in C++: binary search, powers and maximum contiguous subarray
- Dynamic programming: longest common subsequence and the best order to multiply matrices
- A WPF window that runs insertion sort and merge sort on large random lists
- 11 slide decks as PDF and PowerPoint
- Homework sheets that ask for measurements, not only for working code

## 💻 Coding examples

**Sorting**

- [Insertion sort and merge sort in a WPF window](Coding%20Examples/analysis%20of%20algorithms%20coding%20examples)
- [Quicksort](Coding%20Examples/Quick%20Sort%20Algorithm), with a median-of-three version
- [Heapsort](Coding%20Examples/Heap%20Sort), timed against insertion sort
- [Counting sort](Coding%20Examples/Counting%20Sort) · [Bucket sort](Coding%20Examples/Bucket%20Sort) · [Radix sort](Coding%20Examples/Radix%20Sort)

**Divide and conquer (C++)**

- [Binary search](Coding%20Examples/Binary%20Search%20Example)
- [Power of a number](Coding%20Examples/Calculate_Power_Divide_and_Conquer)
- [Maximum contiguous subarray sum](Coding%20Examples/find%20max%20contiguous%20sub%20array%20sum)

**Dynamic programming**

- [Longest common subsequence](Coding%20Examples/LCS%20Dynamic%20Programming)
- [Optimal matrix chain multiplication](Coding%20Examples/Optimal%20Matrix%20Chain%20Multiplication)
- [Listing matrix groupings](Coding%20Examples/Generate%20All%20Matrix%20Combinations)

## 🗂️ Lecture slides

| Deck | Subject | Slides |
|---|---|---|
| 01 | What an algorithm is, correctness and running time | [PDF](Lecture%20Slides/01-Intro.pdf) · [PPTX](Lecture%20Slides/01-Intro.pptx) |
| 02 | Growth rates and asymptotic notation | [PDF](Lecture%20Slides/02-AsymptoticNotation.pdf) · [PPTX](Lecture%20Slides/02-AsymptoticNotation.pptx) |
| 03 | Recurrences and the Master Method | [PDF](Lecture%20Slides/03-SolvingRecurrences.pdf) · [PPTX](Lecture%20Slides/03-SolvingRecurrences.pptx) |
| 04 | Divide and conquer | [PDF](Lecture%20Slides/04-DivideAndConquerDesignParadigm.pdf) · [PPTX](Lecture%20Slides/04-DivideAndConquerDesignParadigm.pptx) |
| 05 | Quicksort and pivot choice | [PDF](Lecture%20Slides/05-Quicksort.pdf) · [PPTX](Lecture%20Slides/05-Quicksort.pptx) |
| 06 | Linear time sorting | [PDF](Lecture%20Slides/06-Linearsorting.pdf) · [PPTX](Lecture%20Slides/06-Linearsorting.pptx) |
| 06 | Radix sort | [PDF](Lecture%20Slides/06-Linearsorting_RadixSort.pdf) · [PPTX](Lecture%20Slides/06-Linearsorting_RadixSort.pptx) |
| 07 | Heaps and heapsort | [PDF](Lecture%20Slides/07-Heapsort.pdf) · [PPTX](Lecture%20Slides/07-Heapsort.pptx) |
| 08 | Dynamic programming | [PDF](Lecture%20Slides/08-Dynamic_Programming.pdf) · [PPTX](Lecture%20Slides/08-Dynamic_Programming.pptx) |
| 09 | Greedy algorithms and job scheduling | [PDF](Lecture%20Slides/09-GreedyAlgorithms.pdf) · [PPTX](Lecture%20Slides/09-GreedyAlgorithms.pptx) |
| 10 | Graphs, vertices and edges | [PDF](Lecture%20Slides/10-Graphs.pdf) · [PPTX](Lecture%20Slides/10-Graphs.pptx) |

## 📝 Homework and exam

- [Homework 1](Home%20Work%201.pdf): average running time of merge sort and insertion sort
- [Homework 2](Home%20Work%202.pdf): quicksort on random, sorted and reversed lists
- [Homework 3](Home%20Work%203.pdf): heapsort, and what happens when one element of a sorted list changes
- [Homework 4](Home%20Work%204.pdf): greedy job scheduling against another method
- [Final exam example](Final%20Exam%20Example.pdf)

## 📺 Related videos

One long live-coding session on a real shortest path problem, and the C# lecture on list methods and nested arrays.

<table>
<tr>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=jRTA0iLjv6M"><img src="https://img.youtube.com/vi/jRTA0iLjv6M/maxresdefault.jpg" width="100%" alt="Instant Pathfinding, No Runtime Calculation: Precompute Every Tile of a Real 2D MMORPG in C#"></a><br><a href="https://www.youtube.com/watch?v=jRTA0iLjv6M"><b>Instant Pathfinding, No Runtime Calculation: Precompute Every Tile of a Real 2D MMORPG in C#</b></a><br><a href="https://furkangozukara.com/videos/instant-pathfinding-no-runtime-calculation-precompute-every-tile-of-a/">Chapters, notes and transcript</a></td>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=ynMDdi6XNkg"><img src="https://img.youtube.com/vi/ynMDdi6XNkg/maxresdefault.jpg" width="100%" alt="C# Programming For Beginners - Lecture 5: Logical Operators, Jagged Arrays, List Methods, Console"></a><br><a href="https://www.youtube.com/watch?v=ynMDdi6XNkg"><b>C# Programming For Beginners - Lecture 5: Logical Operators, Jagged Arrays, List Methods, Console</b></a><br><a href="https://furkangozukara.com/videos/c-programming-for-beginners-lecture-5-logical-operators-jagged-arrays/">Chapters, notes and transcript</a></td>
</tr>
</table>

## 📖 Guides on furkangozukara.com

- [C# Tutorial: Full Course For Beginners 👨‍💻 (FREE) - In English 2022](https://furkangozukara.com/playlists/c-tutorial-full-course-for-beginners-free-in-english-2022/): Programming is the process of creating computer programs that allow users to interact with a computer system to perform specific tasks.
- [C# Programming (Advanced/Intermediate) Full Course 👨‍💻 (FREE)](https://furkangozukara.com/playlists/c-programming-advanced-intermediate-full-course-free/): A Comprehensive Guide to .NET Programming, Database Design.
- [C# .NET Core Programming: Tips - Guides - Best Practices - Tutorials](https://furkangozukara.com/playlists/c-net-core-programming-tips-guides-best-practices-tutorials/): Welcome to our C# .NET Core Programming playlist!
- [Generative AI Full Course: ComfyUI Tutorial for Image, Video, Audio & 3D (14 Lectures)](https://furkangozukara.com/playlists/generative-ai-full-course-comfyui-tutorial-for-image-video-audio-3d/): Learn generative AI on your own computer with this free 14-lecture ComfyUI course: AI images, photo editing, LoRA training, AI video, voice, music and 3D.

## ❓ Questions and answers

**Where is a matrix chain multiplication example in C#?**

In [Optimal Matrix Chain Multiplication](Coding%20Examples/Optimal%20Matrix%20Chain%20Multiplication). It solves the problem once with plain recursion and once with dynamic programming.

**Which examples are written in C++?**

Binary search, the power calculation and the maximum subarray sum. All others are C#.

**Is there a newer version of this algorithms course?**

Yes, [Analysis of Algorithms 2019](https://github.com/FurkanGozukara/Analysis-of-Algorithms-2019) adds a slide deck on complexity classes, new projects and quicksort variants.

## 🔗 SECourses links

[Patreon](https://www.patreon.com/c/SECourses) · [furkangozukara.com](https://furkangozukara.com/) · [YouTube](https://www.youtube.com/@SECourses) · [Discord](https://discord.com/servers/software-engineering-courses-secourses-772774097734074388) · [Stable Diffusion and generative AI hub](https://github.com/FurkanGozukara/Stable-Diffusion) · [About Dr. Furkan Gözükara](https://furkangozukara.com/about/)

<!-- SECOURSES:END -->
