# Temperature-Monitoring_GauranshKumarDubey_202501100700188_ECE-B
Temperature Monitoring System

# Problem Statement:
Build a Python code to display messages according to the temperature received from an assumed IoT system.
Accept max and min limit temperature.
Generate random values for temperature at every 2 second interval.
Compare with the limits to display appropriate value.




# Approach
The program accepts minimum and maximum temperature values from the user.
It uses the random module to generate random temperature values between 0 and 100.
The program runs in a loop and generates a new temperature every 2 seconds using time.sleep(2).
Each generated temperature is compared with the minimum and maximum limits.
If the temperature exceeds the maximum limit, an alert message is displayed indicating the temperature is too high.
If the temperature is below the minimum limit, an alert message is displayed indicating the temperature is too low.
If the temperature is within the limits, a message is displayed indicating it is within the acceptable range.



# sample output
Enter minimum temperature: 10
Enter maximum temperature: 80

Current Temperature: 90       
Alert: Temperature is too high

Current Temperature: 10
Temperature is within acceptable limit

Current Temperature: 65
Temperature is within acceptable limit

Current Temperature: 73
Temperature is within acceptable limit

Current Temperature: 87
Alert: Temperature is too high
