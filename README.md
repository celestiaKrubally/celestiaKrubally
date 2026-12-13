<!--
  Before you commit: replace the two YOUR-REPO-NAME links in "Featured Projects"
  with your real repo names.
-->

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1a1033,45:5e35b1,100:b388ff&height=240&section=header&text=Celestia%20Krubally&fontSize=58&fontColor=ffffff&fontAlignY=40&animation=fadeIn&desc=I%20build%20things%20that%20actually%20run&descAlignY=62&descSize=20" width="100%" alt="Celestia Krubally banner"/>

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1100&color=9B5DE5&center=true&vCenter=true&width=720&lines=Full+stack+%7C+React+Native+%2B+Node+%2B+PostgreSQL;I+write+C+servers+from+scratch+(sockets+and+all);I+build+AI+products+people+actually+use;Dragons.+Many+dragons.)](https://celestiakrubally.github.io)

![Columbia](https://img.shields.io/badge/Columbia_Engineering-1a1033?style=for-the-badge&labelColor=1a1033&color=b388ff)
![CS](https://img.shields.io/badge/B.S._Computer_Science-5e35b1?style=for-the-badge)
![Location](https://img.shields.io/badge/New_York,_NY-7b4397?style=for-the-badge&logo=googlemaps&logoColor=white)

[![Website](https://img.shields.io/badge/Website-9b5de5?style=for-the-badge&logo=githubpages&logoColor=white)](https://celestiakrubally.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-5e35b1?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/celestia-krubally/)
[![Email](https://img.shields.io/badge/Email-7b4397?style=for-the-badge&logo=gmail&logoColor=white)](mailto:celestiakruba@gmail.com)

</div>

<br>

## ✦ About

```python
class Celestia:
    def __init__(self):
        self.school   = "Columbia University, Fu Foundation School of Engineering"
        self.major    = "B.S. Computer Science"
        self.based_in = "New York, NY"
        self.builds   = ["mobile apps with real databases",
                         "AI products with real users",
                         "C code that talks straight to the network"]
        self.loves    = ["shipping real products", "systems programming", "AI + data"]

    def say_hi(self):
        return "Let's build something. 🚀"
```

I like projects where I can see something work and put it in front of people. Start with the projects below, or [say hi](mailto:celestiakruba@gmail.com).

<br>

## ✦ Featured Projects

<table>
<tr>
<td width="50%" valign="top">

### 🌐 HTTP/1.0 Web Server, Client & Lookup Service
![C](https://img.shields.io/badge/C-7b4397?style=flat-square&logo=c&logoColor=white) ![TCP/IP](https://img.shields.io/badge/TCP/IP_Sockets-5e35b1?style=flat-square) ![POSIX](https://img.shields.io/badge/POSIX/Linux-9b5de5?style=flat-square&logo=linux&logoColor=white)

A web server built from scratch in C over raw TCP sockets. No framework, no safety net.
- Serves static files (4KB chunked reads) and dynamic query results
- Validates request lines and URIs, blocking unsupported methods/versions and **path traversal**
- Talks to a backend lookup server over a persistent socket and renders results as HTML tables
- Includes an HTTP/1.0 client with DNS lookup and response parsing

[🔗 View repo](https://github.com/celestiaKrubally/YOUR-REPO-NAME)

</td>
<td width="50%" valign="top">

### 😂 AI Humor & Sentiment Evaluator
![Python](https://img.shields.io/badge/Python-7b4397?style=flat-square&logo=python&logoColor=white) ![REST](https://img.shields.io/badge/REST_APIs-5e35b1?style=flat-square) ![Vercel](https://img.shields.io/badge/Vercel-9b5de5?style=flat-square&logo=vercel&logoColor=white)

A Python web suite for comparing AI outputs side by side, and rating how funny they are.
- Multi-step prompt chains generating outputs across **3 user personas**
- Humor and sentiment scoring pipelines
- **10+ feature/UX improvements** over 5 PM feedback rounds
- Role-restricted admin portal on Vercel with **2-tier RBAC**

[🔗 View repo](https://github.com/celestiaKrubally/YOUR-REPO-NAME)

</td>
</tr>
</table>

<br>

### How the web server fits together

```mermaid
flowchart LR
    A([Browser or HTTP client]) -->|HTTP/1.0 request| B[C web server]
    B -->|static files, 4KB chunks| A
    B -->|persistent socket| C[(Lookup server)]
    C -->|query results| B
    B -->|rendered HTML table| A
    style A fill:#1a1033,stroke:#b388ff,color:#fff
    style B fill:#5e35b1,stroke:#b388ff,color:#fff
    style C fill:#7b4397,stroke:#b388ff,color:#fff
```

<br>

## ✦ Tech Stack

**Languages**

![Python](https://img.shields.io/badge/Python-7b4397?style=for-the-badge&logo=python&logoColor=white)
![C](https://img.shields.io/badge/C-7b4397?style=for-the-badge&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C++-7b4397?style=for-the-badge&logo=cplusplus&logoColor=white)
![Java](https://img.shields.io/badge/Java-7b4397?style=for-the-badge&logo=openjdk&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-7b4397?style=for-the-badge&logo=javascript&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-7b4397?style=for-the-badge&logo=postgresql&logoColor=white)

**Frameworks & Libraries**

![React](https://img.shields.io/badge/React-5e35b1?style=for-the-badge&logo=react&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native-5e35b1?style=for-the-badge&logo=react&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5e35b1?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-5e35b1?style=for-the-badge&logo=flask&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-5e35b1?style=for-the-badge&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-5e35b1?style=for-the-badge&logo=pandas&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-5e35b1?style=for-the-badge&logo=scipy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-5e35b1?style=for-the-badge)
![Librosa](https://img.shields.io/badge/Librosa-5e35b1?style=for-the-badge)

**Tools & Systems**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-9b5de5?style=for-the-badge&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-9b5de5?style=for-the-badge&logo=sqlite&logoColor=white)
![Git](https://img.shields.io/badge/Git-9b5de5?style=for-the-badge&logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Linux/Unix-9b5de5?style=for-the-badge&logo=linux&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-9b5de5?style=for-the-badge&logo=arduino&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-9b5de5?style=for-the-badge&logo=vercel&logoColor=white)
![GitHub Copilot](https://img.shields.io/badge/Copilot-9b5de5?style=for-the-badge&logo=githubcopilot&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude_Code-9b5de5?style=for-the-badge&logo=anthropic&logoColor=white)

<sub>Also: Make · GDB · Valgrind</sub>

<br>

<div align="center">

`NSBE` · `ColorStack Scholar` · `Rewriting the Code` · `Google Code Next Scholar` · `NCWIT Aspirations in Computing Maryland Awardee`

</div>

<br>

## ✦ Let's Connect

Happy to talk about software, research, and building things. Especially the dragons. Reach out on [LinkedIn](https://www.linkedin.com/in/celestia-krubally/), [email me](mailto:celestiakruba@gmail.com), or see the [full site](https://celestiakrubally.github.io).

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:b388ff,55:5e35b1,100:1a1033&height=120&section=footer" width="100%" alt="footer"/>

</div>
