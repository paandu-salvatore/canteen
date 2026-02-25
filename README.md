import java.util.Scanner;

public class Canteen {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);
        int mainChoice, itemChoice, quantity;
        double total = 0;

        StringBuilder billDetails = new StringBuilder();

        do {
            System.out.println("\n====== COLLEGE CANTEEN MENU ======");
            System.out.println("1. Tiffin Items");
            System.out.println("2. Lunch Items");
            System.out.println("3. Tea & Coffee");
            System.out.println("4. Cool Drinks");
            System.out.println("5. Snacks");
            System.out.println("6. Exit");
            System.out.print("Enter your choice: ");
            mainChoice = sc.nextInt();

            String itemName = "";
            double price = 0;

            switch (mainChoice) {

                case 1:
                    System.out.println("\n--- TIFFIN MENU ---");
                    System.out.println("1. Idly - ₹30");
                    System.out.println("2. Punugulu - ₹40");
                    System.out.println("3. Dosa - ₹50");
                    System.out.println("4. Onion Dosa - ₹60");
                    System.out.print("Select item: ");
                    itemChoice = sc.nextInt();

                    switch (itemChoice) {
                        case 1: itemName = "Idly"; price = 30; break;
                        case 2: itemName = "Punugulu"; price = 40; break;
                        case 3: itemName = "Dosa"; price = 50; break;
                        case 4: itemName = "Onion Dosa"; price = 60; break;
                        default: System.out.println("Invalid item!");
                    }
                    break;

                case 2:
                    System.out.println("\n--- LUNCH MENU ---");
                    System.out.println("1. Special Lemon Rice - ₹70");
                    System.out.println("2. Veg Biryani - ₹50");
                    System.out.println("3. Non-Veg Biryani - ₹120");
                    System.out.println("4. Full Meals - ₹150");
                    System.out.print("Select item: ");
                    itemChoice = sc.nextInt();

                    switch (itemChoice) {
                        case 1: itemName = "Special Lemon Rice"; price = 70; break;
                        case 2: itemName = "Veg Biryani"; price = 50; break;
                        case 3: itemName = "Non-Veg Biryani"; price = 120; break;
                        case 4: itemName = "Full Meals"; price = 150; break;
                        default: System.out.println("Invalid item!");
                    }
                    break;

                case 3:
                    System.out.println("\n--- TEA & COFFEE ---");
                    System.out.println("1. Tea - ₹10");
                    System.out.println("2. Coffee - ₹15");
                    System.out.println("3. Boost - ₹20");
                    System.out.print("Select item: ");
                    itemChoice = sc.nextInt();

                    switch (itemChoice) {
                        case 1: itemName = "Tea"; price = 10; break;
                        case 2: itemName = "Coffee"; price = 15; break;
                        case 3: itemName = "Boost"; price = 20; break;
                        default: System.out.println("Invalid item!");
                    }
                    break;

                case 4:
                    System.out.println("\n--- COOL DRINKS ---");
                    System.out.println("1. Water Bottle - ₹20");
                    System.out.println("2. Thums Up - ₹40");
                    System.out.println("3. Sprite - ₹40");
                    System.out.println("4. Maaza - ₹35");
                    System.out.print("Select item: ");
                    itemChoice = sc.nextInt();

                    switch (itemChoice) {
                        case 1: itemName = "Water Bottle"; price = 20; break;
                        case 2: itemName = "Thums Up"; price = 40; break;
                        case 3: itemName = "Sprite"; price = 40; break;
                        case 4: itemName = "Maaza"; price = 35; break;
                        default: System.out.println("Invalid item!");
                    }
                    break;

                case 5:
                    System.out.println("\n--- SNACKS ---");
                    System.out.println("1. Samosa - ₹20");
                    System.out.println("2. Chips - ₹25");
                    System.out.println("3. Biscuit - ₹10");
                    System.out.println("4. Veg Puff / Egg Puff - ₹30");
                    System.out.print("Select item: ");
                    itemChoice = sc.nextInt();

                    switch (itemChoice) {
                        case 1: itemName = "Samosa"; price = 20; break;
                        case 2: itemName = "Chips"; price = 25; break;
                        case 3: itemName = "Biscuit"; price = 10; break;
                        case 4: itemName = "Veg Puff / Egg Puff"; price = 30; break;
                        default: System.out.println("Invalid item!");
                    }
                    break;

                case 6:
                    System.out.println("Thank you! Visit Again 😊");
                    break;

                default:
                    System.out.println("Invalid choice!");
            }

            if (mainChoice >= 1 && mainChoice <= 5 && price > 0) {
                System.out.print("Enter quantity: ");
                quantity = sc.nextInt();

                double subTotal = price * quantity;
                total += subTotal;

                billDetails.append(
                    String.format("%-25s %-10d ₹%-10.2f\n",
                    itemName, quantity, subTotal)
                );
            }

        } while (mainChoice != 6);

        System.out.println("\n==============================================");
        System.out.println("                BILL RECEIPT                 ");
        System.out.println("==============================================");

        System.out.printf("%-25s %-10s %-10s\n",
                "Item", "Quantity", "Subtotal");
        System.out.println("--------------------------------------------------------------");

        System.out.print(billDetails);

        System.out.println("--------------------------------------------------------------");
        System.out.printf("%-25s %-10s ₹%-10.2f\n",
                "Total Amount", "", total);
        System.out.println("==============================================");

        sc.close();
    }
}
