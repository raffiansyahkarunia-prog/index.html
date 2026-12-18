<!doctype html>
<html lang="id">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Digital Clock Overlay - OBS</title>
<style>
  :root {
    --calendar-red: #f10b12;
    --clock-white: #f8f8f8;
    --accent-yellow: #efff00;
    --muted-gray: #686868;
  }
  * { box-sizing: border-box; }
  html, body {
    margin: 0;
    width: 100%;
    height: 100%;
    overflow: hidden;
    background: transparent;
  }
  body {
    font-family: Arial, Helvetica, sans-serif;
    color: var(--clock-white);
  }
  /* Keep the artwork proportional to the 2048 x 640 reference. */
  .overlay {
    width: 100vw;
    height: 31.25vw;
    max-height: 100vh;
    min-height: 1px;
    position: absolute;
    left: 0;
    top: 50%;
    transform: translateY(-50%);
    display: flex;
    align-items: center;
    gap: 7.2%;
    padding: 2.8% 3.1%;
  }
  .calendar {
    width: 21.7%;
    height: 82%;
    flex: 0 0 21.7%;
    border-radius: 12% / 12%;
    overflow: hidden;
    background: #fff;
    color: #000;
    display: flex;
    flex-direction: column;
  }
  .month {
    height: 29%;
    flex: 0 0 29%;
    background: var(--calendar-red);
    color: white;
    display: grid;
    place-items: center;
    font-weight: 900;
    font-size: clamp(18px, 4.25vw, 88px);
    letter-spacing: .015em;
  }
  .day-number {
    flex: 1;
    display: grid;
    place-items: center;
    font-weight: 900;
    font-size: clamp(30px, 10.5vw, 215px);
    line-height: .9;
    padding-top: 2%;
  }
  .calendar-rule {
    height: 3px;
    width: 70%;
    margin: 0 auto;
    background: #dedede;
    flex: 0 0 3px;
  }
  .weekday {
    height: 23%;
    flex: 0 0 23%;
    display: grid;
    place-items: center;
    color: var(--muted-gray);
    font-weight: 900;
    font-size: clamp(14px, 3.35vw, 69px);
  }
  .right {
    min-width: 0;
    flex: 1;
    display: flex;
    flex-direction: column;
    justify-content: center;
    gap: 3.2%;
    transform: translateY(-1%);
  }
  .time {
    white-space: nowrap;
    font-weight: 900;
    font-size: clamp(34px, 15.5vw, 318px);
    letter-spacing: -.055em;
    line-height: .95;
    font-variant-numeric: tabular-nums;
  }
  .location {
    white-space: nowrap;
    color: var(--accent-yellow);
    font-weight: 900;
    font-size: clamp(12px, 4.75vw, 97px);
    letter-spacing: .005em;
    line-height: 1.15;
  }
  @media (max-aspect-ratio: 1/1) {
    .overlay { width: 100vw; height: 31.25vw; }
  }
</style>
</head>
<body>
  <main class="overlay" aria-label="Jam digital dan kalender">
    <section class="calendar">
      <div class="month" id="month">DEC</div>
      <div class="day-number" id="day">14</div>
      <div class="calendar-rule"></div>
      <div class="weekday" id="weekday">MON</div>
    </section>
    <section class="right">
      <div class="time" id="time">23:22:41</div>
      <div class="location" id="location">Jawa Barat, ID&nbsp; &nbsp;2026</div>
    </section>
  </main>
<script>
(() => {
  const timezone = 'Asia/Jakarta';
  const monthNames = ['JAN','FEB','MAR','APR','MAY','JUN','JUL','AUG','SEP','OCT','NOV','DEC'];
  const weekdayNames = ['SUN','MON','TUE','WED','THU','FRI','SAT'];

  function updateClock() {
    const now = new Date();
    const parts = new Intl.DateTimeFormat('en-US', {
      timeZone: timezone,
      year: 'numeric', month: '2-digit', day: '2-digit',
      weekday: 'short', hour: '2-digit', minute: '2-digit',
      second: '2-digit', hourCycle: 'h23'
    }).formatToParts(now);
    const p = Object.fromEntries(parts.map(x => [x.type, x.value]));
    const monthIndex = Number(p.month) - 1;

    document.getElementById('month').textContent = monthNames[monthIndex];
    document.getElementById('day').textContent = p.day;
    document.getElementById('weekday').textContent = p.weekday.toUpperCase();
    document.getElementById('time').textContent = `${p.hour}:${p.minute}:${p.second}`;
    document.getElementById('location').innerHTML =
      `JAWA BARAT, ID&nbsp; - &nbsp;${p.year}`;
  }
  updateClock();
  setInterval(updateClock, 250);
})();
</script>
</body>
</html>
