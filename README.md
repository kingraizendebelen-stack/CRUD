import java.util.ArrayList;
import java.util.Scanner;

public class CRUDWithArrayList {
   
    static class Person {
        private int id;
        private String name;
        private int age;

        public Person(int id, String name, int age) {
            this.id = id;
            this.name = name;
            this.age = age;
        }

        public int getId() { return id; }
        public void setId(int id) { this.id = id; }
        public String getName() { return name; }
        public void setName(String name) { this.name = name; }
        public int getAge() { return age; }
        public void setAge(int age) { this.age = age; }

        @Override
        public String toString() {
            return "ID: " + id + ", Name: " + name + ", Age: " + age;
        }
    }

    private static ArrayList<Person> people = new ArrayList<>();
    private static Scanner scanner = new Scanner(System.in);
    private static int nextId = 1;

    public static void main(String[] args) {
        boolean running = true;
        while (running) {
            System.out.println("\n=== CRUD APPLICATION ===");

            System.out.println("1. Insert New Record (CREATE)");
            System.out.println("2. Display All Records (RETRIEVE)");
            System.out.println("3. Modify Existing Record (UPDATE)");
            System.out.println("4. Delete Record (DELETE)");
            System.out.println("5. Exit");
            System.out.print("Select an option: ");
            
            int choice = scanner.nextInt();
            scanner.nextLine(); 

            switch (choice) {
                case 1:
                    createPerson();
                    break;
                case 2:
                    readAllPeople();
                    break;
                case 3:
                    updatePerson();
                    break;
                case 4:
                    deletePerson();
                    break;
                case 5:
                    running = false;
                    System.out.println("Goodbye! Exiting application...");
                    break;
                default:
                    System.out.println("Invalid option! Please try again.");
            }
        }
        scanner.close();
    }

    private static void createPerson() {
        System.out.print("Enter name: ");
        String name = scanner.nextLine();
        System.out.print("Enter age: ");
        int age = scanner.nextInt();
        people.add(new Person(nextId++, name, age));
        System.out.println("Record inserted successfully!");
    }

    private static void readAllPeople() {
        if (people.isEmpty()) {
            System.out.println("No records available.");
            return;
        }
        System.out.println("\n--- ALL RECORDS ---");
        for (Person p : people) {
            System.out.println(p);
        }
    }

    private static void updatePerson() {
        System.out.print("Enter ID of record to modify: ");
        int id = scanner.nextInt();
        scanner.nextLine(); 
        
        for (Person p : people) {
            if (p.getId() == id) {
                System.out.print("Enter new name: ");
                p.setName(scanner.nextLine());
                System.out.print("Enter new age: ");
                p.setAge(scanner.nextInt());
                System.out.println("Record modified successfully!");
                return;
            }
        }
        System.out.println("Record with ID " + id + " not found.");
    }

    private static void deletePerson() {
        System.out.print("Enter ID of record to delete: ");
        int id = scanner.nextInt();
        
        for (Person p : people) {
            if (p.getId() == id) {
                people.remove(p);
                System.out.println("Record deleted successfully!");
                return;
            }
        }
        System.out.println("Record with ID " + id + " not found.");
    }
}