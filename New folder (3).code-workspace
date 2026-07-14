<!doctype html>
<html lang="ka">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no">
    <title>სქემა</title>
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@4.6.2/dist/css/bootstrap.min.css">
    <style>
      :root{ --primary:#0d6efd; --muted:#6b7280; }
      body { background: #f8fafc; color: #0f172a; }
      .navbar-dark { background: #06273a !important; }
      .navbar-brand { font-weight:700; letter-spacing:0.4px }
      .card { border: none; box-shadow: 0 6px 20px rgba(16,24,40,0.06); border-radius:12px }
      .card-img-top { border-top-left-radius:12px; border-top-right-radius:12px; object-fit:cover; height:180px }
      .btn-primary { background: var(--primary); border-color: var(--primary); }
      .btn-outline-secondary { color: #374151; border-color: #e6e9ef; }
      .hero { background: linear-gradient(135deg, #06273a, var(--primary)); color: white; padding:48px; border-radius:12px; margin-bottom:28px }
      .hero h1 { font-size:2.4rem; font-weight:700 }
      .hero p.lead { font-style:italic; opacity:0.95 }
      .product-thumb { border-radius:8px }
    </style>
  </head>
  <body>
    <nav class="navbar navbar-expand-lg navbar-dark">
      <div class="container">
        <a class="navbar-brand d-flex align-items-center" href="https://www.tbcbank.ge/web/ka/web/guest/tbc-education" target="_blank">
          <img src="{{ url_for('static', filename='images/tbc-logo.svg') }}" alt="TBC Education Logo" style="height: 34px; width: auto;">
        </a>
        <a class="navbar-brand ml-2" href="{{ url_for('index') }}">სქემა</a>
        <button class="navbar-toggler" type="button" data-toggle="collapse" data-target="#navbarNav">
          <span class="navbar-toggler-icon"></span>
        </button>
        <div class="collapse navbar-collapse" id="navbarNav">
          <form class="form-inline my-2 my-lg-0 mr-auto" method="get" action="{{ url_for('index') }}">
            <input class="form-control mr-2" type="search" name="search" value="{{ request.args.get('search','') }}" placeholder="ძებნა"> 
            <button class="btn btn-outline-light" type="submit">ძებნა</button>
          </form>
          <ul class="navbar-nav">
            <li class="nav-item">
              <a class="nav-link" href="{{ url_for('index') }}">მთავარი</a>
            </li>
            <li class="nav-item">
              <a class="nav-link" href="{{ url_for('cart') }}">კალათა ({{ cart_item_count }})</a>
            </li>
            {% if current_user.is_authenticated and current_user.is_admin %}
            <li class="nav-item">
              <a class="nav-link" href="{{ url_for('admin') }}">ადმინი</a>
            </li>
            {% endif %}
          </ul>
          
          
          {% if current_user.is_authenticated %}
          <ul class="navbar-nav">
            
            <li class="nav-item"><span class="navbar-text text-white mr-3">გამარჯობა, {{ current_user.username }}</span></li>
            <li class="nav-item"><a class="nav-link" href="{{ url_for('logout') }}">გამოსვლა</a></li>
            {% else %}
            <li class="nav-item"><a class="nav-link" href="{{ url_for('login') }}">შესვლა</a></li>
            <li class="nav-item"><a class="nav-link" href="{{ url_for('register') }}">რეგისტრაცია</a></li>
            {% endif %}
          </ul>
        </div>
      </div>
    </nav>

    <main class="container py-4">
      {% with messages = get_flashed_messages(with_categories=true) %}
        {% if messages %}
          {% for category, message in messages %}
            <div class="alert alert-{{ category }}">{{ message }}</div>
          {% endfor %}
        {% endif %}
      {% endwith %}

      {% block content %}{% endblock %}
    </main>

    <script src="https://code.jquery.com/jquery-3.3.1.slim.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@4.6.2/dist/js/bootstrap.bundle.min.js"></script>
  </body>
</html>
