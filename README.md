{
  "manifest_version": 3,
  "name": "YouTube Smart Notes",
  "version": "1.0",
  "description": "Take timestamped notes while watching YouTube videos.",
  "permissions": ["storage", "activeTab"],
  "host_permissions": ["https://www.youtube.com/*"],
  "action": {
    "default_popup": "popup.html",
    "default_title": "YouTube Smart Notes"
  },
  "content_scripts": [
    {
      "matches": ["https://www.youtube.com/*"],
      "js": ["content.js"]
    }
  ]
}

function getVideo() {
    return document.querySelector("video");
}

chrome.runtime.onMessage.addListener((message, sender, sendResponse) => {

    const video = getVideo();

    if (!video) {
        sendResponse({ error: "Video not found" });
        return;
    }

    if (message.action === "GET_VIDEO_INFO") {
        sendResponse({
            time: video.currentTime,
            title: document.title,
            url: location.href,
            videoId: new URL(location.href).searchParams.get("v")
        });
    }

    if (message.action === "SEEK") {
        video.currentTime = message.time;
        video.play();
        sendResponse({ success: true });
    }

});

<!DOCTYPE html>
<html>
<head>
    <title>YouTube Smart Notes</title>
    <link rel="stylesheet" href="popup.css">
</head>

<body>

    <h2>▶️ YouTube Smart Notes</h2>

    <div id="videoTitle">Loading video...</div>

    <div class="note-box">
        <textarea id="noteInput"
        placeholder="Write your notes here..."></textarea>

        <button id="addNote">+ Add Note</button>
    </div>

    <h3>Your Notes</h3>

    <div id="notesList"></div>

    <button id="exportNotes">Download Notes</button>

    <script src="popup.js"></script>

</body>
</html>

body {
    width: 340px;
    padding: 15px;
    font-family: Arial, sans-serif;
    background: #111827;
    color: white;
}

h2 {
    color: #60a5fa;
    font-size: 19px;
}

#videoTitle {
    font-size: 12px;
    color: #9ca3af;
    margin-bottom: 15px;
}

textarea {
    width: 95%;
    height: 80px;
    padding: 8px;
    border-radius: 6px;
    resize: vertical;
}

button {
    width: 100%;
    padding: 10px;
    margin-top: 8px;
    background: #2563eb;
    color: white;
    border: none;
    border-radius: 6px;
    cursor: pointer;
}

button:hover {
    background: #1d4ed8;
}

.note {
    background: #1f2937;
    padding: 10px;
    margin: 8px 0;
    border-radius: 6px;
    font-size: 13px;
    overflow-wrap: anywhere;
}

.timestamp {
    color: #60a5fa;
    cursor: pointer;
    font-weight: bold;
}

#exportNotes {
    background: #059669;
}

let currentVideoId = null;
let currentNotes = [];

const noteInput = document.getElementById("noteInput");
const notesList = document.getElementById("notesList");

function formatTime(seconds) {
    const mins = Math.floor(seconds / 60);
    const secs = Math.floor(seconds % 60);

    return ${mins}:${String(secs).padStart(2, "0")};
}

async function getCurrentTab() {
    const tabs = await chrome.tabs.query({
        active: true,
        currentWindow: true
    });

    return tabs[0];
}

async function initialize() {
    const tab = await getCurrentTab();

    if (!tab || !tab.url?.startsWith("https://www.youtube.com/")) {
        document.getElementById("videoTitle").textContent =
            "Open a YouTube video first.";
        document.getElementById("addNote").disabled = true;
        return;
    }

    try {
        const info = await chrome.tabs.sendMessage(tab.id, {
            action: "GET_VIDEO_INFO"
        });

        if (!info || !info.videoId) {
            throw new Error("No video found");
        }

        currentVideoId = info.videoId;

        document.getElementById("videoTitle").textContent =
            info.title;

        const result = await chrome.storage.local.get(currentVideoId);

        currentNotes = result[currentVideoId] || [];

        renderNotes();

    } catch (error) {
        document.getElementById("videoTitle").textContent =
            "Refresh the YouTube video and try again.";
    }
}

async function saveNotes() {
    await chrome.storage.local.set({
        [currentVideoId]: currentNotes
    });
}

function renderNotes() {
    notesList.innerHTML = "";

    currentNotes.forEach((note, index) => {

        const div = document.createElement("div");
        div.className = "note";

        const timestamp = document.createElement("span");
        timestamp.className = "timestamp";
        timestamp.textContent = formatTime(note.time);

        timestamp.addEventListener("click", async () => {
            const tab = await getCurrentTab();

            await chrome.tabs.sendMessage(tab.id, {
                action: "SEEK",
                time: note.time
            });
        });

        const text = document.createElement("p");
        text.textContent = note.text;

        const remove = document.createElement("button");
        remove.textContent = "Delete";

        remove.addEventListener("click", async () => {
            currentNotes.splice(index, 1);
            await saveNotes();
            renderNotes();
        });

        div.append(timestamp, text, remove);
        notesList.appendChild(div);
    });
}

document.getElementById("addNote").addEventListener("click", async () => {

    const text = noteInput.value.trim();

    if (!text || !currentVideoId) return;

    const tab = await getCurrentTab();

    const info = await chrome.tabs.sendMessage(tab.id, {
        action: "GET_VIDEO_INFO"
    });

    if (info.error) return;

    currentNotes.push({
        time: info.time,
        text: text
    });

    await saveNotes();

    noteInput.value = "";

    renderNotes();
});

document.getElementById("exportNotes").addEventListener("click", () => {

    if (!currentNotes.length) {
        alert("No notes to export!");
        return;
    }

    const content = currentNotes.map(note =>
        [${formatTime(note.time)}] ${note.text}
    ).join("\n\n");

    const blob = new Blob([content], {
        type: "text/plain"
    });

    const url = URL.createObjectURL(blob);

    const link = document.createElement("a");
    link.href = url;
    link.download = "YouTube-Smart-Notes.txt";
    link.click();

    URL.revokeObjectURL(url);
});

initialize()
