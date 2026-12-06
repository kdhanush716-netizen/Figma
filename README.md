# Ex09 Event Registration Web Application
# Date:06/12/26
# AIM:
To design, develop and deploy a web application for event registration.

# DESIGN STEPS:
## Step 1:
Create a new frame.

## Step 2:
Select any one preset size of your choice.

## Step 3:
Select the shapes you need.

## Step 4:
Import images as needed.

## Step 5:
Create pages based on your need and link them.

## Step 6:
Validate the HTML and CSS code.

## Step 6:
Publish the website in the given URL.

# DESIGN TOOL:
Figma

# CODE:
```
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Event Registration | Saveetha Engineering College</title>
<link rel="stylesheet" href="{{ url_for('static', filename='style.css') }}">
</head>
<body>
<main class="phone">
  <header class="top">
    <img src="{{ url_for('static', filename='logo.jpg') }}" alt="Saveetha Engineering College logo" class="logo">
    <h1>Saveetha Engineering College</h1>
    <p>Register for a campus event</p>
  </header>

  <form id="form" novalidate>
    <label>Full name
      <input name="name" autocomplete="name" placeholder="Dhanush">
      <small data-for="name"></small>
    </label>
    <label>Email
      <input name="email" type="email" autocomplete="email" placeholder="you@example.com">
      <small data-for="email"></small>
    </label>
    <label>Mobile number
      <input name="phone" type="tel" inputmode="numeric" maxlength="10" autocomplete="tel" placeholder="10-digit number">
      <small data-for="phone"></small>
    </label>
    <label>Department
      <input name="department" placeholder="e.g. Computer Science">
      <small data-for="department"></small>
    </label>
    <label>Year
      <select name="year">
        <option value="">Select year</option>
        <option value="1">1st year</option><option value="2">2nd year</option>
        <option value="3">3rd year</option><option value="4">4th year</option>
      </select>
      <small data-for="year"></small>
    </label>
    <label>Event
      <select name="event">
        <option value="">Choose an event</option>
        {% for e in events %}<option>{{ e }}</option>{% endfor %}
      </select>
      <small data-for="event"></small>
    </label>
    <button type="submit" id="btn">Register</button>
  </form>

  <section id="done" hidden>
    <div class="tick">&#10003;</div>
    <h2 id="doneTitle"></h2>
    <p id="doneText"></p>
    <button type="button" id="again">Register another person</button>
  </section>

  <footer>Be the best</footer>
</main>

<script>
const form = document.getElementById('form');
const done = document.getElementById('done');
const btn = document.getElementById('btn');

form.addEventListener('submit', async (e) => {
  e.preventDefault();
  document.querySelectorAll('small').forEach(s => s.textContent = '');
  btn.disabled = true; btn.textContent = 'Registering…';
  try {
    const res = await fetch('/register', {
      method: 'POST',
      headers: {'Content-Type': 'application/json'},
      body: JSON.stringify(Object.fromEntries(new FormData(form)))
    });
    const data = await res.json();
    if (!data.ok) {
      for (const [k, msg] of Object.entries(data.errors || {})) {
        const el = document.querySelector(`small[data-for="${k}"]`);
        if (el) el.textContent = msg;
      }
    } else {
      document.getElementById('doneTitle').textContent = `You’re registered, ${data.name}`;
      document.getElementById('doneText').textContent = `${data.event} · Registration no. ${String(data.id).padStart(4, '0')}`;
      form.hidden = true; done.hidden = false;
    }
  } catch (err) {
    alert('Could not reach the server. Check that server.py is running.');
  }
  btn.disabled = false; btn.textContent = 'Register';
});

document.getElementById('again').addEventListener('click', () => {
  form.reset(); form.hidden = false; done.hidden = true;
});
</script>
</body>
</html>

```

# OUTPUT:
<img width="1915" height="963" alt="Screenshot 2026-12-06 191302" src="https://github.com/user-attachments/assets/6c8b4895-22aa-43bc-8a5f-927d2ca93f26" />
<img width="1325" height="459" alt="Screenshot 2026-12-06 191416" src="https://github.com/user-attachments/assets/3deec5fa-30fb-4a4c-8f16-aef9ac6f150b" />





# RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
