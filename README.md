# 2133-daksh
import subprocess
import re
import matplotlib.pyplot as plt
host = input("Enter destination IP or hostname (example: 8.8.8.8): ").strip()
count = 10
try:
    result = subprocess.run(
        ["ping", "-c", str(count), "-W", "2", host],
        capture_output=True,
        text=True,
        timeout=30
    )
    output = result.stdout + result.stderr
    # Read transmitted, received and packet-loss values
    summary = re.search(
        r"(\d+)\s+packets transmitted,\s+(\d+)\s+received,.*?([\d.]+)% packet loss",
        output
    )
    if not summary:
        print("Could not read ping statistics.")
        print("Check the destination, internet connection or ping permission.")
        print(output)
    else:
        sent = int(summary.group(1))
        received = int(summary.group(2))
        loss = float(summary.group(3))
        # Extract RTT values from successful replies
        times = [float(x) for x in re.findall(r"time[=<]([\d.]+)\s*ms", output)]
        print("\\n--- Network Report ---")
        print("Destination:", host)
        print("Packets sent:", sent)
        print("Packets received:", received)
        print("Packet loss: {:.1f}%".format(loss))
        if times:
            avg_delay = sum(times) / len(times)
            print("Average round-trip delay: {:.2f} ms".format(avg_delay))
            print("Minimum delay: {:.2f} ms".format(min(times)))
            print("Maximum delay: {:.2f} ms".format(max(times)))
        else:
            avg_delay = 0
            print("No reply times were received.")
        # Graph 1: packet delivery and loss
        lost = max(sent - received, 0)
        plt.figure(figsize=(6, 4))
        plt.bar(["Received", "Lost"], [received, lost])
        plt.title("Network Packet Results")
        plt.ylabel("Number of packets")
        plt.tight_layout()
        plt.savefig("packet_results.png")
        plt.show()
        # Graph 2: round-trip time for each received reply
        if times:
            plt.figure(figsize=(6, 4))
            plt.plot(range(1, len(times) + 1), times, marker="o")
            plt.title("Transmission Delay (Round-Trip Time)")
            plt.xlabel("Received packet number")
            plt.ylabel("Delay (milliseconds)")
            plt.grid(True)
            plt.tight_layout()
            plt.savefig("delay_graph.png")
            plt.show()
except FileNotFoundError:
    print("ping command not found. Install iputils-ping.")
except subprocess.TimeoutExpired:
    print("The ping test took too long and was stopped.")
except Exception as error:
    print("Error:", error)
