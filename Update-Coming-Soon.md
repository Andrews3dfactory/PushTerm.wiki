# 🚀 PushTerm V2 — Development Update

**Created by Andrew's 3D Factory**

PushTerm V2 is officially in development! V2 is a major step forward from the original PushTerm terminal application. The goal is to create a modern, web-based 3D printing automation platform with printer connectivity, print monitoring, G-code tools, and automated print workflows.

We're building V2 to make managing prints easier, reduce manual steps, and eventually make consecutive printing more accessible.

---

## ✅ What's Been Accomplished So Far

### 🖥️ 1. New V2 Interface

- The new dark, futuristic, space-inspired UI design is complete.
- The main application layout has been established.
- Dedicated areas for file management, terminal tools, and print queue features have been designed.
- The File Tab is functional.

### 📁 2. G-code File Tools

- G-code can be generated and modified directly inside the V2 application.
- The File Tab brings the core file-processing capabilities of the original terminal version into the new interface.
- The goal is to make preparing print files easier without relying on the original terminal workflow.

### 🖨️ 3. Printer Discovery

Development has progressed on connecting directly to the Bambu Lab X1 Carbon over the local network.

Work completed includes:

- UDP printer discovery.
- Exploring SSDP discovery.
- Processing printer discovery information.
- Preventing duplicate printer entries.
- Matching discovered printers with saved printer profiles.
- Successfully testing printer discovery with a physical printer.

### 🔐 4. Secure Connection Development

Work has also been done on:

- TLS certificate verification.
- MQTT authentication.
- Developing the connection process for communicating with the printer.

Printer discovery and connection groundwork are important steps toward full printer integration.

---

## 🛠️ What's Still Being Developed?

There is still plenty of work ahead!

### 📡 1. Live Printer Information

We are working toward displaying information such as:

- Printer status.
- Print progress.
- Nozzle and bed temperatures.
- Current print information.
- Connection status.

Reliable live printer telemetry is still being investigated.

### 📊 2. Printer Monitoring

The next goal is to connect printer information to the V2 interface so users can monitor their printer without constantly checking the printer itself.

### ⚙️ 3. G-code Monitoring

Further development is needed to connect G-code processing with the printer and print-job workflow.

### 🔄 4. Automated Print Removal

**V1:** PushTerm V1 uses a push-off mechanism that moves the printer’s toolhead to push the finished print off the build plate after the printer has cooled down. However, V1 restarts the G-code from the beginning of the file to perform the push-off process, which can take a long time.

**V2:** I’m working on making automated print removal much faster and more efficient. Instead of restarting the entire G-code file from the beginning, V2 will aim to jump directly to the print-removal commands while the printer is running live. This should avoid unnecessary delays and get the printer ready for its next print sooner.

V2 will also improve how purge lines are handled:
- **First print:** The printer will perform its normal purge line at the beginning of the automation.
- **Following prints:** The printer will skip the purge line and go straight into printing, saving time between prints.

Another important change is that **PushTerm V2 will require an additional 3D-printed bed attachment**. This attachment will act as the bed binding for the push-off system, providing the required mounting or connection point for the mechanism.

The overall goal is to make print removal faster and more reliable, reduce unnecessary printer movements and delays, and make consecutive printing smoother with less manual intervention.

### 🔁 5. Consecutive Printing

We are also working toward allowing users to prepare multiple prints and eventually automate the transition between completed jobs.

This requires careful handling of printer startup procedures, temperatures, G-code, and printer states.

### 🧪 6. Testing and Reliability

Before V2 is ready for release, we still need to:

- Complete printer integration.
- Test connection reliability.
- Handle unexpected printer states and connection interruptions.
- Validate automated workflows.
- Test complete print-to-print operation.
- Improve setup instructions and troubleshooting documentation.

---

## 🎯 The Overall Goal

The vision for PushTerm V2 is to bring everything together in one application:

- Manage G-code files.
- Discover and connect to supported printers.
- Monitor active prints.
- Manage print jobs.
- Automate print removal.
- Work toward consecutive printing.

The interface and file-processing foundation are in place, and printer discovery and connection groundwork have been tested. Full printer integration and automation are still in development.

**PushTerm V2 is not finished yet, but development is moving forward!**

---

## 💡 Have Ideas or Questions About PushTerm V2?

We want to hear from the community!

If you have:
- Ideas for new features.
- Suggestions for improving the interface.
- Questions about V2 development.
- Ideas for printer automation.
- Feedback about what you'd like to see in PushTerm.

Please get in touch!

**📧 Email: [andrews3dfactorycontact@gmail.com](mailto:andrews3dfactorycontact@gmail.com)**

Your ideas and feedback are welcome and could help shape the future of PushTerm.

---

**Thank you for supporting Andrew's 3D Factory and PushTerm!**

More development updates will be shared as V2 progresses.

*Andrew's 3D Factory*