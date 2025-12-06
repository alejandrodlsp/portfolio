<template>
  <div class="terminal-container">
    <div class="terminal-header">
      <div class="terminal-buttons">
        <div class="terminal-button close"></div>
        <div class="terminal-button minimize"></div>
        <div class="terminal-button maximize"></div>
      </div>
      <div class="terminal-title">alejandro@portfolio:~$</div>
      <div class="spacer"></div>
    </div>
    
    <div class="terminal-body" ref="terminalBody" @click="focusInput">
      <div class="terminal-line welcome">
        <div class="output">
          Welcome to Alejandro's Portfolio Terminal v1.0.0<br>
          Type '<span class="highlight">help</span>' to see available commands.
        </div>
      </div>
      
      <div 
        v-for="(entry, index) in history" 
        :key="index" 
        class="terminal-line"
      >
        <div class="command-line">
          <span class="prompt">{{ getPrompt(entry.path) }}</span>
          <span class="command">{{ entry.command }}</span>
        </div>
        <div v-if="entry.output" class="output" v-html="entry.output"></div>
      </div>
      
      <div class="terminal-line current">
        <span class="prompt">{{ currentPrompt }}</span>
        <input 
          ref="terminalInput"
          v-model="currentCommand"
          @keyup.enter="executeCommand"
          @keyup.up="previousCommand"
          @keyup.down="nextCommand"
          @input="handleInput"
          class="terminal-input"
          spellcheck="false"
          autocomplete="off"
        />
      </div>
    </div>
  </div>
  
  <MatrixEffect v-if="showMatrix" @close="closeMatrix" />
</template>

<script setup>
import { ref, onMounted, nextTick, computed } from 'vue'
import fileSystemData from '../data/filesystem.json'
import projectsData from '../data/projects.json'
import experienceData from '../data/experience.json'
import MatrixEffect from './MatrixEffect.vue'

// Process filesystem data to handle special types
const processFileSystemData = (data) => {
  const processed = JSON.parse(JSON.stringify(data)) // Deep clone
  
  const processNode = (node) => {
    if (node.type === 'projects') {
      // Convert projects type to directory with project children
      node.type = 'directory'
      node.children = {}
      
      projectsData.forEach(project => {
        node.children[project.name] = {
          type: 'directory',
          children: {
            'README.md': {
              type: 'file',
              content: project.content
            }
          }
        }
      })
    } else if (node.type === 'experience_file') {
      // Convert experience type to file with JSON content
      node.type = 'file'
      node.content = JSON.stringify(experienceData, null, 2)
    } else if (node.children) {
      // Process all children recursively
      for (const child of Object.values(node.children)) {
        processNode(child)
      }
    }
  }
  
  processNode(processed['/'])
  return processed
}

const terminalBody = ref(null)
const terminalInput = ref(null)
const currentCommand = ref('')
const history = ref([])
const commandHistory = ref([])
const historyIndex = ref(-1)
const currentPath = ref('/')
const showMatrix = ref(false)

let audioContext = null
const soundEnabled = ref(true)
const fileSystem = ref(processFileSystemData(fileSystemData))

const currentPrompt = computed(() => getPrompt(currentPath.value))

const getPrompt = (path) => {
  return `alejandro@portfolio:${path}$ `
}

const resolvePath = (path) => {
  if (path.startsWith('/')) {
    return path
  } else if (path === '..') {
    // Handle parent directory
    const pathParts = currentPath.value.split('/').filter(part => part !== '')
    if (pathParts.length > 0) {
      pathParts.pop()
      return '/' + pathParts.join('/')
    } else {
      return '/'
    }
  } else if (path === '.') {
    return currentPath.value
  } else {
    let newPath = currentPath.value
    if (!newPath.endsWith('/')) newPath += '/'
    newPath += path
    return newPath.replace(/\/+/g, '/').replace(/\/$/, '') || '/'
  }
}

const getFile = (path) => {
  const resolvedPath = resolvePath(path)
  const pathParts = resolvedPath.split('/').filter(part => part !== '')
  
  let current = fileSystem.value['/']
  
  for (const part of pathParts) {
    if (current.children && current.children[part]) {
      current = current.children[part]
    } else {
      return null
    }
  }
  
  return current
}

const commands = {
  help: () => {
    return `Available commands:

<span class="command-help">help</span>           - Show this help message
<span class="command-help">whoami</span>         - Display current user
<span class="command-help">pwd</span>            - Show current directory
<span class="command-help">ls</span> [path]      - List directory contents
<span class="command-help">cd</span> &lt;path&gt;      - Change directory
<span class="command-help">cat</span> &lt;file&gt;     - Display file contents
<span class="command-help">clear</span>          - Clear the terminal
<span class="command-help">date</span>           - Show current date and time
<span class="command-help">echo</span> &lt;text&gt;    - Display text
<span class="command-help">projects-stats</span> - Show detailed project statistics (real-time GitHub data)
<span class="command-help">matrix</span>         - Enter the Matrix...

Navigation tips:
- Use <span class="highlight">↑/↓</span> arrows for command history
- Paths can be absolute (/projects) or relative (projects)
- Use <span class="highlight">..</span> to go to parent directory`
  },
  whoami: () => 'asantos#alejandro de los santos',
  pwd: () => currentPath.value,
  date: () => new Date().toString(),
  clear: () => {
    history.value = []
    return ''
  },
  ls: (args) => {
    const targetPath = args.length > 0 ? args[0] : '.'
    const resolvedPath = targetPath === '.' ? currentPath.value : resolvePath(targetPath)
    const directory = getFile(resolvedPath)
    
    if (!directory) {
      return `<span class="error">ls: cannot access '${targetPath}': No such file or directory</span>`
    }
    
    if (directory.type !== 'directory') {
      return `<span class="error">ls: ${targetPath}: Not a directory</span>`
    }
    
    if (!directory.children || Object.keys(directory.children).length === 0) {
      return ''
    }
    
    const items = Object.entries(directory.children)
      .map(([name, item]) => {
        if (item.type === 'directory') {
          return `<span class="directory">${name}/</span>`
        } else {
          return `<span class="file">${name}</span>`
        }
      })
    
    return items.join('\n')
  },
  cd: (args) => {
    if (args.length === 0) {
      currentPath.value = '/'
      return ''
    }
    
    const targetPath = resolvePath(args[0])
    const directory = getFile(targetPath)
    
    if (!directory) {
      return `<span class="error">cd: ${args[0]}: No such file or directory</span>`
    }
    
    if (directory.type !== 'directory') {
      return `<span class="error">cd: ${args[0]}: Not a directory</span>`
    }
    
    currentPath.value = targetPath
    return ''
  },
  cat: (args) => {
    if (args.length === 0) {
      return `<span class="error">cat: missing file operand</span>`
    }
    
    const file = getFile(args[0])
    
    if (!file) {
      return `<span class="error">cat: ${args[0]}: No such file or directory</span>`
    }
    
    if (file.type !== 'file') {
      return `<span class="error">cat: ${args[0]}: Is a directory</span>`
    }
    
    return file.content.replace(/\n/g, '<br>')
  },
  
  echo: (args) => {
    return args.join(' ')
  },
  
  matrix: () => {
    showMatrix.value = true
    return '<span class="success">Loading Matrix... Press any key to exit</span>'
  },

  'projects-stats': () => {
    const loadingOutput = `Projects Statistics Dashboard 🔄 Loading real-time data from GitHub...`

    setTimeout(() => updateProjectStats(), 10)
    return loadingOutput
  }
}

const fetchUserRepositories = async (username = 'alejandrodlsp') => {
  try {
    // Fetch repos sorted by stars in descending order
    const apiUrl = `https://api.github.com/users/${username}/repos?per_page=100&sort=stargazers&direction=desc`
    
    const response = await fetch(apiUrl)
    if (!response.ok) return []
    
    const repos = await response.json()

    return repos.map(repo => ({
      name: repo.name,
      fullName: repo.full_name,
      stars: repo.stargazers_count,
      forks: repo.forks_count,
      issues: repo.open_issues_count,
      size: repo.size,
      language: repo.language,
      lastUpdate: new Date(repo.updated_at).toLocaleDateString(),
      description: repo.description,
      url: repo.html_url,
      isPublic: !repo.private
    }))
  } catch (error) {
    console.warn('Error fetching GitHub repositories:', error)
    return []
  }
}

const updateProjectStats = async () => {
  try {
    const allRepos = await fetchUserRepositories()

    const topRepos = allRepos
      .filter(repo => repo.isPublic && repo.stars >= 0)
      .sort((a, b) => b.stars - a.stars)
      .slice(0, 5)
    
    const totalStars = allRepos.reduce((sum, repo) => sum + repo.stars, 0)
    const totalForks = allRepos.reduce((sum, repo) => sum + repo.forks, 0)
    const totalIssues = allRepos.reduce((sum, repo) => sum + repo.issues, 0)

    const output = generateProjectStatsOutput(
      allRepos.length,
      topRepos,
      totalStars,
      totalForks,
      totalIssues,
    )

    const lastEntry = history.value[history.value.length - 1]
    if (lastEntry && lastEntry.command === 'projects-stats') {
      lastEntry.output = output
    }
    
    await nextTick()
    scrollToBottom()
  } catch (error) {
    const lastEntry = history.value[history.value.length - 1]
    if (lastEntry && lastEntry.command === 'projects-stats') {
      lastEntry.output = `Error loading GitHub data. Please try again.`
    }
  }
}

const generateProjectStatsOutput = (totalProjects, notableRepos, totalStars, totalForks, totalIssues) => {
  let output = `<strong class="highlight">Projects Statistics</strong> - <i>Fetched from GitHub API</i>

Total Repos: ${totalProjects.toString()} | Notable Repos: ${notableRepos.length.toString()} | Stars: ${totalStars.toString()} |
Forks: ${totalForks.toString()} | Issues: ${totalIssues.toString()}

`

  if (notableRepos.length > 0) {
    output += `<strong class="highlight">Top GitHub Repositories (by stars):</strong></br>`
    notableRepos.forEach((repo) => {
      output += `
<strong>${repo.fullName}</strong>
${repo.language || 'N/A'}

  <span>${repo.stars} stars</span> | <span>${repo.forks} forks</span> |
  <span>${repo.issues} issues</span> | <span>Last updated @ ${repo.lastUpdate}</span> |</br>
`
    })
  }

  return output
}

const executeCommand = async () => {
  const command = currentCommand.value.trim()
  if (!command) return

  commandHistory.value.push(command)
  historyIndex.value = commandHistory.value.length
  
  const [cmd, ...args] = command.split(' ')
  
  const entry = {
    command: command,
    path: currentPath.value,
    output: ''
  }
  
  if (commands[cmd]) {
    try {
      entry.output = commands[cmd](args)
    } catch (error) {
      entry.output = `<span class="error">Error executing command: ${error.message}</span>`
    }
  } else {
    entry.output = `<span class="error">Command not found: ${cmd}. Type 'help' for available commands.</span>`
  }
  
  history.value.push(entry)
  currentCommand.value = ''
  
  await nextTick()
  scrollToBottom()
}

const previousCommand = () => {
  if (historyIndex.value > 0) {
    historyIndex.value--
    currentCommand.value = commandHistory.value[historyIndex.value]
  }
}

const nextCommand = () => {
  if (historyIndex.value < commandHistory.value.length - 1) {
    historyIndex.value++
    currentCommand.value = commandHistory.value[historyIndex.value]
  } else {
    historyIndex.value = commandHistory.value.length
    currentCommand.value = ''
  }
}

const scrollToBottom = () => {
  if (terminalBody.value) {
    terminalBody.value.scrollTop = terminalBody.value.scrollHeight
  }
}

const focusInput = () => {
  terminalInput.value?.focus()
}

const closeMatrix = () => {
  showMatrix.value = false
  setTimeout(() => focusInput(), 0)
}

const initAudio = () => {
  try {
    audioContext = new (window.AudioContext || window.webkitAudioContext)()
  } catch (error) {
    console.warn('Audio context not supported:', error)
    soundEnabled.value = false
  }
}

const playClickSound = () => {
  if (!audioContext || !soundEnabled.value) return
  
  try {
    const oscillator = audioContext.createOscillator()
    const gainNode = audioContext.createGain()
    
    oscillator.connect(gainNode)
    gainNode.connect(audioContext.destination)
    
    // Create a quick click sound
    oscillator.type = 'square'
    oscillator.frequency.setValueAtTime(800, audioContext.currentTime)
    oscillator.frequency.exponentialRampToValueAtTime(400, audioContext.currentTime + 0.05)
    
    gainNode.gain.setValueAtTime(0.1, audioContext.currentTime)
    gainNode.gain.exponentialRampToValueAtTime(0.01, audioContext.currentTime + 0.1)
    
    oscillator.start(audioContext.currentTime)
    oscillator.stop(audioContext.currentTime + 0.1)
  } catch (error) {
    console.warn('Error playing click sound:', error)
  }
}

const handleInput = (event) => {
  playClickSound()
}

onMounted(() => {
  terminalInput.value?.focus()
  initAudio()

  document.addEventListener('click', (e) => {
    if (terminalBody.value?.contains(e.target)) {
      setTimeout(() => focusInput(), 0)
    }
  })
})
</script>

<style scoped>
.terminal-container {
  background: var(--terminal-bg);
  border-radius: 12px;
  box-shadow: var(--shadow-terminal);
  overflow: hidden;
  height: 600px;
  display: flex;
  flex-direction: column;
  font-family: var(--font-mono);
}

.terminal-header {
  display: flex;
  align-items: center;
  padding: 0.75rem 1.25rem;
  background: var(--terminal-header);
  border-bottom: 1px solid var(--terminal-border);
  gap: 1rem;
}

.terminal-buttons {
  display: flex;
  gap: 0.75rem;
}

.terminal-button {
  width: 14px;
  height: 14px;
  border-radius: 50%;
  box-shadow: var(--shadow-button);
}

.terminal-button.close {
  background: var(--red-light);
}

.terminal-button.minimize {
  background: var(--yellow-light);
}

.terminal-button.maximize {
  background: var(--green-light);
}

.terminal-title {
  color: var(--terminal-text);
  font-size: 0.85rem;
  font-weight: 500;
  text-shadow: var(--text-shadow-subtle);
}

.spacer {
  flex: 1;
}

.terminal-body {
  flex: 1;
  padding: 1.5rem;
  background: var(--terminal-bg);
  overflow-y: auto;
  font-size: 0.9rem;
  line-height: 1.5;
}

.terminal-line {
  margin-bottom: 0.5rem;
}

.terminal-line.welcome .output {
  color: var(--green-light);
  margin-bottom: 1rem;
}

.terminal-line.current {
  display: flex;
  align-items: center;
}

.command-line {
  margin-bottom: 0.25rem;
}

.prompt {
  color: var(--green-light);
  font-weight: 500;
  user-select: none;
}

.command {
  color: var(--terminal-text);
  margin-left: 0.5rem;
}

.terminal-input {
  background: transparent;
  border: none;
  color: var(--terminal-text);
  font-family: inherit;
  font-size: inherit;
  outline: none;
  flex: 1;
  margin-left: 0.5rem;
}

.output {
  color: var(--text-muted);
  margin-left: 1rem;
  white-space: pre-wrap;
  word-wrap: break-word;
}

/* Command styling */
.command-help {
  color: var(--accent-primary);
  font-weight: 500;
}

.highlight {
  color: var(--yellow-light);
  font-weight: 500;
}

.error {
  color: var(--red-light);
}

.directory {
  color: var(--accent-tertiary);
  font-weight: 500;
}

.file {
  color: var(--terminal-text);
}

/* Scrollbar styling */
.terminal-body::-webkit-scrollbar {
  width: 8px;
}

.terminal-body::-webkit-scrollbar-track {
  background: var(--terminal-header);
}

.terminal-body::-webkit-scrollbar-thumb {
  background: var(--terminal-border);
  border-radius: 4px;
}

.terminal-body::-webkit-scrollbar-thumb:hover {
  background: var(--accent-tertiary);
}

@media (max-width: 768px) {
  .terminal-container {
    height: 500px;
  }
  
  .terminal-body {
    padding: 1rem;
    font-size: 0.8rem;
  }
}
</style>
