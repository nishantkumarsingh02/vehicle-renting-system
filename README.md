# vehicle-renting-system
The given program is designed to eliminate the risk of human error in maintenance of rental transactions and rental information and record of customers.

# Dictionary storing vehicle types, available count, and rent per hour
vehicles = {
    "Scooter": {"count": 3, "rent": 250},
    "Bike": {"count": 5, "rent": 350},
    "Hatchback": {"count": 6, "rent": 550},
    "Sedan": {"count": 3, "rent": 600},
    "MPV": {"count": 4, "rent": 750},
    "SUV": {"count": 5, "rent": 850}
}

# List to store rental records
rental_records = []

def rent_vehicle():
    print("\n--- Vehicle Rental Form ---")
    name = input("Name of the customer: ")

    # Shows available vehicles
    print("\nAvailable Vehicles:")
    for v, info in vehicles.items():
        print(f"{v}: {info['count']} available, Rent = £{info['rent']} per hour")

    vehicle_type = input("\nType of vehicle: ")

    #To Check availability
    if vehicle_type not in vehicles:
        print("Invalid vehicle type!")
        return
    
    if vehicles[vehicle_type]["count"] == 0:
        print(f"Sorry, {vehicle_type} is currently not available.")
        return

    checkout_time = input("Checkout time of vehicle: ")
    checkin_time = input("Expected Check-in time of vehicle: ")
    time_rented = float(input("Time for which vehicle was rented (in hours): "))

    rent_per_hour = vehicles[vehicle_type]["rent"]
    total_rent = time_rented * rent_per_hour

    # To Reduce vehicle count (mark as unavailable)
    vehicles[vehicle_type]["count"] -= 1

    #To Store record
    rental_records.append({
        "name": name,
        "vehicle": vehicle_type,
        "checkout": checkout_time,
        "checkin": checkin_time,
        "hours": time_rented,
        "total_rent": total_rent
    })

    print(f"\nVehicle rented successfully to {name}!")
    print(f"Total rent: £{total_rent}")


def return_vehicle():
    print("\n--- Vehicle Return Section ---")
    name = input("Enter customer name returning vehicle: ")
    found = False

    for record in rental_records:
        if record["name"].lower() == name.lower():
            vehicles[record["vehicle"]]["count"] += 1  #To Mark vehicle as available again
            rental_records.remove(record)
            print(f"{record['vehicle']} returned by {name}. Vehicle is now available again.")
            found = True
            break

    if not found:
        print("No record found for that customer.")


# Main loop
while True:
    print("\n--- VEHICLE RENTING SYSTEM ---")
    print("1. Rent a Vehicle")
    print("2. Return a Vehicle")
    print("3. View Available Vehicles")
    print("4. Exit")
    
    choice = input("Enter choice: ")

    if choice == "1":
        rent_vehicle()
    elif choice == "2":
        return_vehicle()
    elif choice == "3":
        print("\nCurrent Vehicle Availability:")
        for v, info in vehicles.items():
            print(f"{v}: {info['count']} available")
    elif choice == "4":
        print("Exiting system...")
        break
    else:
        print("Invalid option. Try again.")**
