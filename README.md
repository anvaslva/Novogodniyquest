# Novogodniyquest
New year play game
import random

QUESTION_BANK = [
    # Алгебра — лёгкий
    {
        "topic": "algebra", "diff": "easy",
        "q": "Дед Мороз купил подарки. Вычислите значение выражения: √81 − √16.",
        "options": ["5", "7", "65", "4"],
        "answer": 0,
        "exp": "√81 = 9, √16 = 4. Значит 9 − 4 = 5.",
    },
    {
        "topic": "algebra", "diff": "easy",
        "q": "Решите уравнение: x² = 49.",
        "options": ["7", "−7 и 7", "0 и 7", "24,5"],
        "answer": 1,
        "exp": "Квадрат и 7, и −7 равен 49, поэтому два корня: −7 и 7.",
    },
    {
        "topic": "algebra", "diff": "easy",
        "q": "Упростите дробь (12a²b) / (4ab) при a ≠ 0, b ≠ 0.",
        "options": ["3a", "3b", "3ab", "8a"],
        "answer": 0,
        "exp": "12 / 4 = 3, a² / a = a, b / b = 1. Итого 3a.",
    },
    # Алгебра — средний
    {
        "topic": "algebra", "diff": "medium",
        "q": "По теореме Виета найдите сумму и произведение корней уравнения x² − 7x + 10 = 0.",
        "options": ["Сумма 7, произведение 10", "Сумма −7, произведение 10", "Сумма 10, произведение 7", "Сумма 7, произведение −10"],
        "answer": 0,
        "exp": "Для x² + px + q = 0: x₁ + x₂ = −p = 7, x₁·x₂ = q = 10.",
    },
    {
        "topic": "algebra", "diff": "medium",
        "q": "Найдите корни квадратного уравнения x² − 5x + 6 = 0.",
        "options": ["1 и 6", "2 и 3", "−2 и −3", "−1 и 6"],
        "answer": 1,
        "exp": "2 + 3 = 5 и 2 · 3 = 6. Корни: 2 и 3.",
    },
    {
        "topic": "algebra", "diff": "medium",
        "q": "Решите неравенство: 3x − 5 > 7.",
        "options": ["x > 4", "x < 4", "x > 2", "x > 12"],
        "answer": 0,
        "exp": "3x > 12 ⇒ x > 4.",
    },
    # Алгебра — сложный
    {
        "topic": "algebra", "diff": "hard",
        "q": "При каком значении k уравнение x² − 6x + k = 0 имеет ровно один корень?",
        "options": ["6", "9", "12", "36"],
        "answer": 1,
        "exp": "Дискриминант D = (−6)² − 4k = 36 − 4k = 0 ⇒ k = 9.",
    },
    {
        "topic": "algebra", "diff": "hard",
        "q": "Упростите выражение: √50 + √18 − √8.",
        "options": ["6√2", "8√2", "5√2", "4√2"],
        "answer": 0,
        "exp": "√50 = 5√2, √18 = 3√2, √8 = 2√2. Итого (5 + 3 − 2)√2 = 6√2.",
    },
    # Геометрия — лёгкий
    {
        "topic": "geometry", "diff": "easy",
        "q": "Сумма углов любого выпуклого четырёхугольника (например, новогодней открытки) равна:",
        "options": ["180°", "270°", "360°", "540°"],
        "answer": 2,
        "exp": "По формуле 180°·(n − 2) при n = 4 получаем 360°.",
    },
    {
        "topic": "geometry", "diff": "easy",
        "q": "Найдите площадь прямоугольника со сторонами 6 см и 9 см.",
        "options": ["30 см²", "54 см²", "15 см²", "27 см²"],
        "answer": 1,
        "exp": "S = a · b = 6 · 9 = 54 см².",
    },
    {
        "topic": "geometry", "diff": "easy",
        "q": "В прямоугольном треугольнике катеты равны 3 и 4. Чему равна гипотенуза?",
        "options": ["5", "6", "7", "√7"],
        "answer": 0,
        "exp": "По теореме Пифагора: c² = 3² + 4² = 9 + 16 = 25 ⇒ c = 5.",
    },
    # Геометрия — средний
    {
        "topic": "geometry", "diff": "medium",
        "q": "Найдите площадь трапеции с основаниями 6 см и 10 см и высотой 5 см.",
        "options": ["40 см²", "80 см²", "30 см²", "50 см²"],
        "answer": 0,
        "exp": "S = ((a + b) / 2) · h = ((6 + 10) / 2) · 5 = 8 · 5 = 40 см².",
    },
    {
        "topic": "geometry", "diff": "medium",
        "q": "Диагонали ромба равны 8 см и 12 см. Чему равна его площадь?",
        "options": ["96 см²", "48 см²", "20 см²", "40 см²"],
        "answer": 1,
        "exp": "S = (d₁ · d₂) / 2 = (8 · 12) / 2 = 48 см².",
    },
    {
        "topic": "geometry", "diff": "medium",
        "q": "Один из углов параллелограмма равен 65°. Чему равен соседний с ним угол?",
        "options": ["65°", "115°", "125°", "90°"],
        "answer": 1,
        "exp": "Соседние углы параллелограмма в сумме дают 180°: 180° − 65° = 115°.",
    },
    # Геометрия — сложный
    {
        "topic": "geometry", "diff": "hard",
        "q": "В прямоугольном треугольнике гипотенуза равна 13 см, один из катетов — 5 см. Найдите площадь треугольника.",
        "options": ["30 см²", "60 см²", "32,5 см²", "24 см²"],
        "answer": 0,
        "exp": "Второй катет: √(13² − 5²) = √(169 − 25) = √144 = 12 см. Площадь: (5 · 12) / 2 = 30 см².",
    },
    {
        "topic": "geometry", "diff": "hard",
        "q": "Вписанный угол в окружности равен 38°. Чему равен центральный угол, опирающийся на ту же дугу?",
        "options": ["19°", "38°", "76°", "142°"],
        "answer": 2,
        "exp": "Центральный угол вдвое больше вписанного, опирающегося на ту же дугу: 38° · 2 = 76°.",
    },
]

TOPIC_LABELS = {"algebra": "Алгебра", "geometry": "Геометрия"}
DIFF_LABELS = {"easy": "Лёгкий", "medium": "Средний", "hard": "Сложный"}
POINTS_MAP = {"easy": 10, "medium": 20, "hard": 30}


def choose_option(title: str, choices: list[tuple[str, str]]) -> str:
    print(f"\n{title}")
    for i, (key, label) in enumerate(choices, start=1):
        print(f"  {i}. {label}")
    while True:
        raw = input("Введите номер: ").strip()
        if raw.isdigit() and 1 <= int(raw) <= len(choices):
            return choices[int(raw) - 1][0]
        print("Нужно ввести корректный номер из списка.")


def run_game() -> None:
    print("🎄 НОВОГОДНИЙ МАТКВЕСТ — 8 КЛАСС (Python)")
    print("Отвечайте на задачи, копите серию и берегите жизни ❄️\n")

    while True:
        topic = choose_option(
            "1. Выберите тему:",
            [
                ("mix", "Микс (всё сразу)"),
                ("algebra", "Алгебра"),
                ("geometry", "Геометрия"),
            ],
        )
        diff = choose_option(
            "2. Выберите сложность:",
            [
                ("all", "Все уровни"),
                ("easy", "Лёгкий"),
                ("medium", "Средний"),
                ("hard", "Сложный"),
            ],
        )

        pool = [
            q for q in QUESTION_BANK
            if (topic == "mix" or q["topic"] == topic)
            and (diff == "all" or q["diff"] == diff)
        ] or list(QUESTION_BANK)

        random.shuffle(pool)
        questions = pool[:10]

        score = 0
        streak = 0
        best_streak = 0
        lives = 3
        correct_count = 0

        for idx, q in enumerate(questions, start=1):
            print("\n" + "-" * 50)
            print(
                f"Вопрос {idx}/{len(questions)} | Очки: {score} | "
                f"Серия: {streak} | Жизни: {'❄️' * lives if lives > 0 else '—'}"
            )
            print(f"[{TOPIC_LABELS[q['topic']]} • {DIFF_LABELS[q['diff']]}]")
            print(q["q"])

            for i, opt in enumerate(q["options"], start=1):
                print(f"  {i}) {opt}")

            while True:
                raw = input("Ваш ответ (1-4): ").strip()
                if raw.isdigit() and 1 <= int(raw) <= len(q["options"]):
                    user_idx = int(raw) - 1
                    break
                print("Введите число от 1 до 4.")

            if user_idx == q["answer"]:
                correct_count += 1
                streak += 1
                best_streak = max(best_streak, streak)
                bonus = 5 if streak >= 3 else 0
                gained = POINTS_MAP[q["diff"]] + bonus
                score += gained
                print(f"✅ Верно! +{gained} очков")
                print(f"   Разбор: {q['exp']}")
            else:
                streak = 0
                lives -= 1
                right_text = q["options"][q["answer"]]
                print(f"❌ Неверно. Правильный ответ: {right_text}")
                print(f"   Разбор: {q['exp']}")

            if lives <= 0:
                print("\n☃️ Жизни закончились — квест завершён досрочно.")
                break

        ratio = correct_count / len(questions)
        if ratio >= 0.85:
            rank = "🏆 Новогодний Гений!"
        elif ratio >= 0.55:
            rank = "🎄 Снежный Знаток!"
        else:
            rank = "☃️ Ученик Снеговика"

        print("\n" + "=" * 50)
        print(rank)
        print(f"Очков: {score}")
        print(f"Правильно: {correct_count}/{len(questions)}")
        print(f"Лучшая серия: {best_streak}")
        print("=" * 50)

        again = input("\nСыграть ещё раз? (д/н): ").strip().lower()
        if again not in {"д", "да", "y", "yes"}:
            print("До встречи на уроках! С наступающим!")
            break


if __name__ == "__main__":
    run_game()
