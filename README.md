# UMaT-Stuff

Coursework from the University of Mines and Technology (UMaT): programming exercises, small apps, simulation models, system design and lab reports, kept in one place.

Open [`index.html`](index.html) in a browser for a page that links to each project.

## What is in here

| Folder | Course area | What it contains |
|---|---|---|
| [`Maths-with-python`](Maths-with-python/) | Programming basics | Short scripts (primes, Fibonacci, factorial, Armstrong numbers, tables) plus `math_suite.py`, which collects them as tested functions |
| [`OOP-Quiz`](OOP-Quiz/) | Object-oriented programming | Wild Farm simulator: animal classes that eat different foods, with inheritance and abstract base classes |
| [`cryptograph-biometrics`](cryptograph-biometrics/) | Information security | Tkinter app with DES (CBC) and RSA written from scratch, a face or fingerprint check before decryption, and speed benchmarks |
| [`crud_app`](crud_app/) | Web programming | PHP and MySQL user manager: register, sign in, edit and delete users |
| [`Web-Programming-Quiz`](Web-Programming-Quiz/) | Web programming | HTML and CSS layout exercise with screenshots of each step |
| [`Mobile-App`](Mobile-App/) | Mobile development | Flutter calculator (three Dart files) |
| [`simulation-projects-anylogic`](simulation-projects-anylogic/) | Simulation and modelling | AnyLogic models: bank tellers, epidemic, smart factory, and Tebrebie junction traffic (before and after, with report and slides) |
| [`inventory-system`](inventory-system/) | Systems analysis | Inventory system design: ER, use case, context and flow diagrams, slides |
| [`level-300`](level-300/) | Level 300 | Reports and submissions: AI and ML notebooks, information security labs, ARP spoofing lab, IoT Wi-Fi assignment, Active Directory compromise project, simulation coursework |

## Run the code

Requirements: Python 3.9 or newer for the Python folders.

Maths and OOP (no packages needed):

```bash
cd Maths-with-python && python -m unittest test_math_suite.py   # 8 tests
cd OOP-Quiz && python main.py && python -m unittest test.py       # 3 tests
```

Cryptography and biometrics app:

```bash
cd cryptograph-biometrics
pip install opencv-python numpy Pillow matplotlib
python app.py        # GUI
python rsa.py        # RSA demo in the terminal
```

PHP CRUD app (needs PHP and MySQL, for example XAMPP):

1. Import `crud_app/schema.sql`. It creates the `crud_db` database and the `users` table.
2. Set the MySQL user and password in `crud_app/config.php`.
3. Serve the folder, for example `php -S localhost:8000 -t crud_app`, and open `http://localhost:8000`.

Passwords are stored with `password_hash` and queries use prepared statements.

Flutter calculator: run `flutter create calculator`, copy the three files from `Mobile-App/calculator_app/` into its `lib/` folder, then `flutter run`.

AnyLogic models: open the `.alp` files in AnyLogic (the free Personal Learning Edition is enough).

## Licence

MIT for the code. See [LICENSE](LICENSE). Reports and coursework documents are the author's own submissions.
