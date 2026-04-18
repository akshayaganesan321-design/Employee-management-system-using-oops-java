import java.util.*;

class Employee {
    int id;
    String name;

    Employee(int id, String name) {
        this.id = id;
        this.name = name;
    }

    double calculateSalary() {
        return 0;
    }

    void show() {
        System.out.println("ID: " + id + ", Name: " + name + ", Salary: " + calculateSalary());
    }
}

class Manager extends Employee {
    double bonus;

    Manager(int id, String name, double bonus) {
        super(id, name);
        this.bonus = bonus;
    }

    double calculateSalary() {
        return 50000 + bonus;
    }
}

class Developer extends Employee {
    double overtime;

    Developer(int id, String name, double overtime) {
        super(id, name);
        this.overtime = overtime;
    }

    double calculateSalary() {
        return 30000 + overtime;
    }
}

class Department {
    ArrayList<Employee> list = new ArrayList<>();

    void add(Employee e) {
        list.add(e);
    }

    void showAll() {
        for (Employee e : list) {
            e.show();
        }
    }
}

public class Employeesystem {
    public static void main(String[] args) {
        Department d = new Department();

        Employee e1 = new Manager(1, "Alice", 10000);
        Employee e2 = new Developer(2, "Bob", 5000);

        d.add(e1);
        d.add(e2);

        d.showAll();
    }
}

