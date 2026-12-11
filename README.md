# my-english-teacher
My personal AI English teacher

<script>
const mic = document.getElementById("mic");
const chat = document.getElementById("chat");
const status = document.getElementById("status");

const SpeechRecognition =
  window.SpeechRecognition ||
  window.webkitSpeechRecognition;

let recognition;
let isListening = false;
let gotResult = false;

if (SpeechRecognition) {
  recognition = new SpeechRecognition();

  recognition.lang = "en-US";
  recognition.continuous = false;
  recognition.interimResults = false;
  recognition.maxAlternatives = 1;

  recognition.onstart = () => {
    isListening = true;
    gotResult = false;
    mic.style.background = "#e64c65";
    status.textContent = "Listening... Speak now!";
  };

  recognition.onresult = (event) => {
    const words = event.results[0][0].transcript;

    gotResult = true;

    const message = document.createElement("div");
    message.className = "message";
    message.textContent = "You said: " + words;

    chat.appendChild(message);
    status.textContent = "Speech recognized successfully!";
  };

  recognition.onerror = (event) => {
    status.textContent =
      "Error: " + event.error +
      ". Check microphone permission and internet.";
  };

  recognition.onend = () => {
    isListening = false;
    mic.style.background = "#2879e8";

    if (!gotResult &&
        status.textContent === "Listening... Speak now!") {
      status.textContent =
        "No speech detected. Tap and try again.";
    }
  };

  mic.onclick = () => {
    if (isListening) return;

    try {
      recognition.start();
    } catch (error) {
      status.textContent = "Please try again.";
    }
  };

} else {
  status.textContent =
    "Speech recognition is not supported. Try Chrome.";
}
</script>
