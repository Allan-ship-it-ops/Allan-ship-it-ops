<div align="center">
  
  [![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=24&pause=1000&color=00E5FF&center=true&width=600&&background=0A0C10&border=1E293B&borderRadius=12&width=600&height=65&lines=Maintenable;Python+%26+C%23;Automation;Clean+Code)](https://git.io/typing-svg)
  
</div>

<div align="center">

![Banner](./Allan-ship-it-ops.svg)

</div>

### `{ about_me }`

I am a beginner in software development and editing, focused on building a solid foundation in programming. I am currently studying logic, automation, and application development using **Python**, **C#**, and **VS Code**, always aiming to grow one project at a time.

* **Current focus:** Programming fundamentals, scripts, and code structure.
* **Environment:** Setup and productivity in Visual Studio Code.
* **Goal:** Turning ideas into functional and well-organized software.

### `{ stack }`

| Category | Technologies |
| :--- | :--- |
| **Languages** | ![Languages](https://skillicons.dev/icons?i=py,cs&theme=dark) |
| **Tools** | ![Tools](https://skillicons.dev/icons?i=vscode,git,github&theme=dark) |

<br/>

### `{ stats }`

<div align="center">

![GitHub Streak](https://streak-stats.demolab.com?user=Allan-ship-it-ops&theme=dark&background=0D1117&border=1F2937&ring=00E5FF&fire=00E5FF&currStreakNum=FFFFFF&sideNums=00E5FF&currStreakLabel=38BDF8&sideLabels=38BDF8&dates=8B949E)

</div>

<br/>


### `{ projects }`

<table>
  <tr>
    <td width="50%" valign="top">
      <h4 align="center">File Organizer CLI</h4>
      <p>Automated CLI tool in <b>Python</b> that scans messy directories and sorts files into categorized subfolders by extension.</p>
      <p>
        <img src="https://img.shields.io/badge/Stack-0D1117?style=flat-square" />
        <img src="https://img.shields.io/badge/Python-00B4D8?style=flat-square" />
        <img src="https://img.shields.io/badge/CLI-1E293B?style=flat-square" />
        <img src="https://img.shields.io/badge/Automation-0284C7?style=flat-square" />
      </p>
      <a href="https://github.com/Allan-ship-it-ops/file-organizer-py">
        <img src="https://img.shields.io/badge/Repository-161B22?style=flat-square&logo=github&logoColor=00E5FF" />
      </a>
    </td>
    <td width="50%" valign="top">
      <h4 align="center">C# Task Manager CLI</h4>
      <p>Lightweight console task manager built with <b>C#</b> and <b>.NET</b> featuring interactive commands and local JSON persistence.</p>
      <p>
        <img src="https://img.shields.io/badge/Stack-0D1117?style=flat-square" />
        <img src="https://img.shields.io/badge/CSharp-38BDF8?style=flat-square" />
        <img src="https://img.shields.io/badge/.NET-003554?style=flat-square" />
        <img src="https://img.shields.io/badge/JSON-1E293B?style=flat-square" />
      </p>
      <a href="https://github.com/Allan-ship-it-ops/cli-task-manager-cs">
        <img src="https://img.shields.io/badge/Repository-161B22?style=flat-square&logo=github&logoColor=00E5FF" />
      </a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4 align="center">Password Vault CLI</h4>
      <p>Cryptographically secure password generator and strength analyzer built using Python's <code>secrets</code> module.</p>
      <p>
        <img src="https://img.shields.io/badge/Stack-0D1117?style=flat-square" />
        <img src="https://img.shields.io/badge/Python-00B4D8?style=flat-square" />
        <img src="https://img.shields.io/badge/Security-0284C7?style=flat-square" />
        <img src="https://img.shields.io/badge/CLI-1E293B?style=flat-square" />
      </p>
      <a href="https://github.com/Allan-ship-it-ops/password-vault-cli">
        <img src="https://img.shields.io/badge/Repository-161B22?style=flat-square&logo=github&logoColor=00E5FF" />
      </a>
    </td>
    <td width="50%" valign="top">
      <h4 align="center">System Monitor CLI</h4>
      <p>Real-time console diagnostic utility in <b>C#</b> that inspects OS architecture, CPU cores, RAM usage, and disk capacity.</p>
      <p>
        <img src="https://img.shields.io/badge/Stack-0D1117?style=flat-square" />
        <img src="https://img.shields.io/badge/CSharp-38BDF8?style=flat-square" />
        <img src="https://img.shields.io/badge/.NET-003554?style=flat-square" />
        <img src="https://img.shields.io/badge/Diagnostics-0284C7?style=flat-square" />
      </p>
      <a href="https://github.com/Allan-ship-it-ops/system-monitor-cs">
        <img src="https://img.shields.io/badge/Repository-161B22?style=flat-square&logo=github&logoColor=00E5FF" />
      </a>
    </td>
  </tr>
</table>

<details>
  <summary><b>File Organizer CLI: details and flow</b></summary>
  <br/>
  <ul>
    <li>Scans target directory paths using Python's <code>pathlib</code> module.</li>
    <li>Maps file extensions into 5 predefined categories (Images, Documents, Archives, Code, Executables).</li>
    <li>Safely creates destination subfolders and moves files via <code>shutil</code>.</li>
  </ul>
</details>

<details>
  <summary><b>C# Task Manager CLI: details and flow</b></summary>
  <br/>
  <ul>
    <li>Models immutable tasks using modern C# <code>record</code> types.</li>
    <li>Serializes and deserializes task state automatically to <code>tasks.json</code> via <code>System.Text.Json</code>.</li>
    <li>Supports listing, adding, and toggling completion states through an interactive loop.</li>
  </ul>
</details>

<details>
  <summary><b>Password Vault CLI: details and flow</b></summary>
  <br/>
  <ul>
    <li>Generates unpredictable passwords using <code>secrets.choice()</code> instead of pseudo-random generators.</li>
    <li>Evaluates password entropy across 4 criteria: length, mixed casing, numbers, and special symbols.</li>
  </ul>
</details>

<details>
  <summary><b>System Monitor CLI: details and flow</b></summary>
  <br/>
  <ul>
    <li>Queries hardware and OS metadata via <code>RuntimeInformation</code> and <code>Environment</code>.</li>
    <li>Calculates active process memory footprint in megabytes and drive utilization percentages via <code>DriveInfo</code>.</li>
  </ul>
</details>

<br/>

### `{ special_thanks }`

```python
haters_log = {
    "FênixSpeedy-chan": {
        "comment": "Melhore",
        "contribution": "Motivação gratuita pra v2.0",
        "own_github_profile": None  # 404 Not Found
    }
}
```
