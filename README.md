
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Aljean Mae's 18th Birthday</title>

  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      min-height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 30px 15px;
      font-family: Georgia, 'Times New Roman', serif;
      background: linear-gradient(135deg, #fce4ec, #fff7fa, #d9d9df);
      color: #66515c;
    }

    .book {
      width: 100%;
      max-width: 650px;
      min-height: 650px;
      background: #fffafd;
      border: 5px double #c0c0c8;
      border-radius: 12px;
      box-shadow: 0 15px 40px rgba(100, 70, 90, 0.2);
      overflow: hidden;
      position: relative;
    }

    .cover {
      min-height: 640px;
      padding: 60px 30px;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      text-align: center;
      background: linear-gradient(145deg, #f8dce7, #fff8fb, #e5e5eb);
    }

    .cover .small {
      font-size: 15px;
      letter-spacing: 5px;
      text-transform: uppercase;
      color: #9b7889;
      margin-bottom: 25px;
    }

    .cover h1 {
      font-size: clamp(38px, 8vw, 65px);
      font-weight: normal;
      line-height: 1.15;
      color: #9d7188;
      margin-bottom: 15px;
    }

    .cover .subtitle {
      font-size: 19px;
      font-style: italic;
      color: #8c7b87;
      margin-bottom: 35px;
    }

    .flower {
      font-size: 35px;
      margin: 20px 0;
      color: #b98da2;
    }

    button {
      border: 1px solid #b99aaa;
      background: #fffafd;
      color: #896b7b;
      padding: 13px 30px;
      border-radius: 30px;
      font-family: inherit;
      font-size: 15px;
      cursor: pointer;
      transition: 0.3s;
      margin-top: 20px;
    }

    button:hover {
      background: #eacbd9;
      transform: translateY(-2px);
    }

    .inside {
      display: none;
      padding: 45px 30px;
      text-align: center;
      animation: fadeIn 0.8s ease;
    }

    .inside h2 {
      font-size: 35px;
      font-weight: normal;
      color: #a47790;
      margin-bottom: 10px;
    }

    .inside .intro {
      font-size: 16px;
      line-height: 1.8;
      margin: 20px auto;
      max-width: 480px;
    }

    .divider {
      width: 100px;
      height: 1px;
      background: #c5a7b6;
      margin: 25px auto;
    }

    .event-details {
      margin: 25px auto;
      line-height: 2;
      font-size: 17px;
    }

    .event-details strong {
      color: #9d7188;
    }

    .program-title {
      font-size: 23px;
      color: #a47790;
      margin: 30px 0 18px;
      font-weight: normal;
    }

    .programs {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 12px;
      max-width: 460px;
      margin: 0 auto;
    }

    .program {
      padding: 18px 10px;
      background: #fbedf3;
      border: 1px solid #e2cbd6;
      border-radius: 10px;
    }

    .program h3 {
      font-size: 19px;
      color: #9d7188;
      margin-bottom: 7px;
      font-weight: normal;
    }

    .program p {
      font-size: 13px;
      line-height: 1.5;
    }

    .closing {
      font-style: italic;
      line-height: 1.8;
      margin: 30px auto 10px;
      max-width: 450px;
    }

    .signature {
      font-size: 25px;
      color: #a47790;
      margin-top: 15px;
      font-style: italic;
    }

    @keyframes fadeIn {
      from {
        opacity: 0;
        transform: translateY(10px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    @media (max-width: 480px) {
      .inside {
        padding: 35px 18px;
      }

      .programs {
        grid-template-columns: 1fr;
      }

      .cover {
        min-height: 580px;
      }

      .inside h2 {
        font-size: 29px;
      }
    }
  </style>
</head>

<body>

  <main class="book">

    <!-- FRONT COVER -->
    <section class="cover" id="cover">
      <p class="small">A Special Celebration</p>

      <div class="flower">✿ ❀ ✿</div>

      <h1>Aljean Mae<br>Francisco</h1>

      <p class="subtitle">A New Chapter Begins</p>

      <div class="divider"></div>

      <p>Join us as we celebrate</p>
      <h2 style="font-size: 42px; color: #a47790; margin-top: 10px;">
        The 18th Birthday
      </h2>

      <button onclick="openBook()">Open Invitation ♡</button>
    </section>

    <!-- INSIDE INVITATION -->
    <section class="inside" id="inside">

      <div class="flower">✿</div>

      <h2>You're Invited!</h2>

      <p class="intro">
        Eighteen years of memories, laughter, and countless blessings.
        As I begin another beautiful chapter of my life, I would be
        delighted to celebrate this special milestone with you.
      </p>

      <div class="divider"></div>

      <h2>Aljean Mae Francisco</h2>
      <p style="font-style: italic; margin-top: 8px;">
        warmly invites you to celebrate her 18th birthday
      </p>

      <div class="event-details">
        <p><strong>DATE</strong></p>
        <p>January 11, 2027</p>

        <p><strong>TIME</strong></p>
        <p>7:00 PM</p>

        <p><strong>VENUE</strong></p>
        <p>Aroma Hotel</p>
      </div>

      <div class="divider"></div>

      <h3 class="program-title">The Four Birthday Traditions</h3>

      <div class="programs">

        <div class="program">
          <h3>18 Speeches</h3>
          <p>Meaningful words, heartfelt messages, and wishes from special people.</p>
        </div>

        <div class="program">
          <h3>18 Blooms</h3>
          <p>A beautiful tradition celebrating love, grace, and new beginnings.</p>
        </div>

        <div class="program">
          <h3>18 Sparks</h3>
          <p>Eighteen wishes and bright moments to make the celebration memorable.</p>
        </div>

        <div class="program">
          <h3>18 Keepsakes</h3>
          <p>Special tokens and memories to treasure for years to come.</p>
        </div>

      </div>

      <div class="divider"></div>

      <p class="closing">
        Your presence would make this celebration even more meaningful.
        I hope to share this unforgettable evening with you!
      </p>

      <p class="signature">With love, Aljean Mae ♡</p>

      <button onclick="closeBook()">Close Invitation</button>

    </section>

  </main>

  <script>
    function openBook() {
      document.getElementById("cover").style.display = "none";
      document.getElementById("inside").style.display = "block";
    }

    function closeBook() {
      document.getElementById("inside").style.display = "none";
      document.getElementById("cover").style.display = "flex";
    }
  </script>

</body>
</html>
