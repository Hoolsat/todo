# todo2
class TodoList:
    def __init__(self):
        self.tasks = []
    
    def add_task(self, task):
        self.tasks.append({"task": task, "completed": False})
        print(f"Задача '{task}' добавлена!")
    
    def view_tasks(self):
        if not self.tasks:
            print("Список задач пуст!")
            return
        
        print("\n--- Ваши задачи ---")
        for i, task in enumerate(self.tasks, 1):
            status = "✓" if task["completed"] else " "
            print(f"{i}. [{status}] {task['task']}")
    
    def complete_task(self, task_number):
        try:
            self.tasks[task_number-1]["completed"] = True
            print(f"Задача {task_number} выполнена!")
        except IndexError:
            print("Неверный номер задачи!")
    
    def delete_task(self, task_number):
        try:
            removed_task = self.tasks.pop(task_number-1)
            print(f"Задача '{removed_task['task']}' удалена!")
        except IndexError:
            print("Неверный номер задачи!")

def main():
    todo = TodoList()
    
    while True:
        print("\n=== To-Do List ===")
        print("1. Добавить задачу")
        print("2. Посмотреть задачи")
        print("3. Выполнить задачу")
        print("4. Удалить задачу")
        print("5. Выйти")
        
        choice = input("Выберите действие: ")
        
        if choice == "1":
            task = input("Введите задачу: ")
            todo.add_task(task)
        elif choice == "2":
            todo.view_tasks()
        elif choice == "3":
            todo.view_tasks()
            try:
                task_num = int(input("Номер задачи для выполнения: "))
                todo.complete_task(task_num)
            except ValueError:
                print("Введите число!")
        elif choice == "4":
            todo.view_tasks()
            try:
                task_num = int(input("Номер задачи для удаления: "))
                todo.delete_task(task_num)
            except ValueError:
                print("Введите число!")
        elif choice == "5":
            print("До свидания!")
            break
        else:
            print("Неверный выбор!")

if __name__ == "__main__":
    main()
