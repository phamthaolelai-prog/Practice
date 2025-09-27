<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>App Luyện Từ Tiếng Anh</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      text-align: center;
      background-color: #f0f8ff;
      padding: 20px;
    }
    h1 {
      color: #0066cc;
    }
    button {
      margin: 10px;
      padding: 12px 20px;
      font-size: 16px;
      border: none;
      border-radius: 8px;
      cursor: pointer;
    }
    .btn-speak {
      background-color: #4CAF50;
      color: white;
    }
    .btn-mic {
      background-color: #ff9800;
      color: white;
    }
    #result {
      font-size: 18px;
      margin-top: 20px;
      font-weight: bold;
    }
  </style>
</head>
<body>
  <h1>Ứng dụng Luyện Từ Tiếng Anh</h1>
  <p><b>Từ cần luyện:</b> <span id="word">apple</span></p>

  <!-- Nút nghe âm bản ngữ -->
  <button class="btn-speak" onclick="speakWord()">🔊 Nghe âm</button>
  
  <!-- Nút ghi âm học sinh -->
  <button class="btn-mic" onclick="startRecording()">🎤 Thu âm</button>

  <p id="result"></p>

  <script>
    const word = document.getElementById("word").innerText;
    const resultEl = document.getElementById("result");

    // Phát âm chuẩn bản ngữ
    function speakWord() {
      const utterance = new SpeechSynthesisUtterance(word);
      utterance.lang = "en-US";
      speechSynthesis.speak(utterance);
    }

    // Ghi âm và chấm điểm
    function startRecording() {
      if (!('webkitSpeechRecognition' in window)) {
        alert("Trình duyệt không hỗ trợ nhận diện giọng nói!");
        return;
      }
      const recognition = new webkitSpeechRecognition();
      recognition.lang = "en-US";
      recognition.interimResults = false;
      recognition.maxAlternatives = 1;

      recognition.start();
      resultEl.innerText = "Đang nghe... Hãy đọc từ!";

      recognition.onresult = function(event) {
        const transcript = event.results[0][0].transcript.toLowerCase();
        const confidence = event.results[0][0].confidence;

        let score = Math.round(confidence * 10);
        if (score < 1) score = 1;

        if (transcript.includes(word.toLowerCase())) {
          if (score >= 8) {
            resultEl.innerText = `Excellent! 🎉 Điểm: ${score}/10`;
          } else {
            resultEl.innerText = `Good! 👍 Điểm: ${score}/10`;
          }
        } else {
          resultEl.innerText = `You can do it better 😅. Điểm: ${score}/10 (Bạn đọc: ${transcript})`;
        }
      };

      recognition.onerror = function() {
        resultEl.innerText = "Có lỗi khi ghi âm, hãy thử lại!";
      };
    }
  </script>
</body>
</html>
