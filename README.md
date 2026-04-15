# Python_codes
Python automation

import time

# Threshold for ABS activation
SLIP_THRESHOLD = 0.2

def calculate_slip(vehicle_speed, wheel_speed):
    if vehicle_speed == 0:
        return 0
    return (vehicle_speed - wheel_speed) / vehicle_speed


def abs_controller(vehicle_speed, wheel_speed):
    slip = calculate_slip(vehicle_speed, wheel_speed)

    print(f"Vehicle Speed: {vehicle_speed} km/h, Wheel Speed: {wheel_speed} km/h, Slip: {slip:.2f}")

    if slip > SLIP_THRESHOLD:
        print("⚠️ ABS ACTIVATED - Reducing Brake Pressure")
        return "ABS_ACTIVE"
    else:
        print("✅ Normal Braking")
        return "NORMAL"


# Simulated test scenario (wheel locking condition)
def run_abs_test():
    print("\n--- ABS Test Start ---\n")

    vehicle_speed = 80  # km/h

    # Simulate wheel speed drop (locking scenario)
    wheel_speeds = [80, 75, 60, 40, 20, 10, 5, 30, 60, 80]

    results = []

    for ws in wheel_speeds:
        state = abs_controller(vehicle_speed, ws)
        results.append((ws, state))
        time.sleep(0.5)

    print("\n--- Test Summary ---")
    for ws, state in results:
        print(f"Wheel Speed: {ws} → {state}")


if __name__ == "__main__":
    run_abs_test()
