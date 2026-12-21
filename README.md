import json
from pathlib import Path
from datetime import datetime

DATA_FILE = Path("skills_data.json")


def load_data():
    if not DATA_FILE.exists():
        return {"skills": []}

    try:
        data = json.loads(DATA_FILE.read_text(encoding="utf-8"))
        if isinstance(data, dict) and isinstance(data.get("skills"), list):
            return {
                "skills": [
                    item for item in data["skills"]
                    if isinstance(item, dict)
                    and isinstance(item.get("id"), int)
                ]
            }
    except (json.JSONDecodeError, OSError):
        print("Warning: Could not load saved skill data.")

    return {"skills": []}


def save_data(data):
    DATA_FILE.write_text(
        json.dumps(data, indent=4),
        encoding="utf-8"
    )


def next_id(items):
    return max(
        (item.get("id", 0) for item in items),
        default=0
    ) + 1


def find_skill(data, skill_id):
    return next(
        (skill for skill in data["skills"]
         if skill.get("id") == skill_id),
        None
    )


def add_skill(data):
    name = input("Skill name: ").strip()
    category = input("Skill category: ").strip()

    if not name or not category:
        print("Skill name and category are required.")
        return

    if any(
        item.get("name", "").lower() == name.lower()
        for item in data["skills"]
    ):
        print("This skill already exists.")
        return

    try:
        current = int(input("Current proficiency (1-10): "))
        target = int(input("Target proficiency (1-10): "))

        if not 1 <= current <= 10 or not 1 <= target <= 10:
            raise ValueError
    except ValueError:
        print("Proficiency values must be between 1 and 10.")
        return

    skill = {
        "id": next_id(data["skills"]),
        "name": name,
        "category": category,
        "current_level": current,
        "target_level": target,
        "sessions": []
    }

    data["skills"].append(skill)
    save_data(data)
    print("Skill added successfully.")


def log_practice(data):
    try:
        skill_id = int(input("Enter skill ID: "))
    except ValueError:
        print("Invalid skill ID.")
        return

    skill = find_skill(data, skill_id)

    if not skill:
        print("Skill not found.")
        return

    try:
        duration = float(input("Practice duration in minutes: "))
        if duration <= 0:
            print("Duration must be greater than zero.")
            return
    except ValueError:
        print("Enter a valid duration.")
        return

    notes = input("Practice notes: ").strip()

    session = {
        "date": datetime.now().strftime("%Y-%m-%d %H:%M"),
        "duration_minutes": duration,
        "notes": notes
    }

    skill.setdefault("sessions", []).append(session)
    save_data(data)

    print("Practice session recorded.")


def update_level(data):
    try:
        skill_id = int(input("Enter skill ID: "))
        level = int(input("New proficiency level (1-10): "))
    except ValueError:
        print("Please enter valid numbers.")
        return

    if not 1 <= level <= 10:
        print("Proficiency must be between 1 and 10.")
        return

    skill = find_skill(data, skill_id)

    if not skill:
        print("Skill not found.")
        return

    skill["current_level"] = level
    save_data(data)
    print("Proficiency level updated.")


def show_skills(data):
    if not data["skills"]:
        print("No skills registered.")
        return

    print("\nSKILL DEVELOPMENT OVERVIEW")

    for skill in data["skills"]:
        current = skill.get("current_level", 0)
        target = skill.get("target_level", 0)
        sessions = skill.get("sessions", [])

        total_minutes = sum(
            session.get("duration_minutes", 0)
            for session in sessions
            if isinstance(session, dict)
            and isinstance(
                session.get("duration_minutes"), (int, float)
            )
        )

        print("-" * 40)
        print(f"ID: {skill.get('id')}")
        print(f"Skill: {skill.get('name')}")
        print(f"Category: {skill.get('category')}")
        print(f"Current level: {current}/10")
        print(f"Target level: {target}/10")
        print(f"Practice sessions: {len(sessions)}")
        print(f"Total practice time: {total_minutes:.0f} minutes")


def show_report(data):
    if not data["skills"]:
        print("No learning data available.")
        return

    total_sessions = 0
    total_minutes = 0

    print("\nLEARNING PROGRESS REPORT")

    for skill in data["skills"]:
        sessions = skill.get("sessions", [])

        minutes = sum(
            session.get("duration_minutes", 0)
            for session in sessions
            if isinstance(session, dict)
            and isinstance(
                session.get("duration_minutes"), (int, float)
            )
        )

        total_sessions += len(sessions)
        total_minutes += minutes

        current = skill.get("current_level", 0)
        target = skill.get("target_level", 0)

        print(
            f"{skill.get('name')}: "
            f"{current}/{target} proficiency | "
            f"{minutes:.0f} minutes practiced"
        )

    print(f"\nTotal skills: {len(data['skills'])}")
    print(f"Total sessions: {total_sessions}")
    print(f"Total practice time: {total_minutes:.0f} minutes")


def main():
    data = load_data()

    while True:
        print("\nFREELANCE SKILL DEVELOPMENT TRACKER")
        print("1. Add a skill")
        print("2. Log practice session")
        print("3. Update proficiency level")
        print("4. View all skills")
        print("5. Generate progress report")
        print("6. Exit")

        choice = input("Choose an option: ").strip()

        if choice == "1":
            add_skill(data)
        elif choice == "2":
            log_practice(data)
        elif choice == "3":
            update_level(data)
        elif choice == "4":
            show_skills(data)
        elif choice == "5":
            show_report(data)
        elif choice == "6":
            print("Skill tracker closed.")
            break
        else:
            print("Invalid option. Please try again.")


if __name__ == "__main__":
    main()
