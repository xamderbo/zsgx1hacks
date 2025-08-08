# WebXR QR Code Viewer

This is a simple WebXR application that uses your device's camera to detect a QR code and displays a 3D object in augmented reality when the code is found.

## How to Run

Because this application uses WebXR and requires camera access, it must be served from a secure context (HTTPS or localhost). You cannot simply open the `index.html` file in your browser from the local filesystem.

Here's how to run it using a simple local web server:

1.  **Navigate to the `webxr_app` directory:**
    Open your terminal or command prompt and change to this directory.
    ```bash
    cd webxr_app
    ```

2.  **Start a local web server.**
    If you have Python 3 installed, you can run:
    ```bash
    python -m http.server
    ```
    If you have Python 2, use:
    ```bash
    python -m SimpleHTTPServer
    ```
    This will start a server, usually on port 8000.

3.  **Access the application:**
    Open a web browser on a mobile device connected to the same network and navigate to:
    `http://<your-local-ip-address>:8000`
    (e.g., `http://192.168.1.10:8000`)

    If you are running on the same machine, you can use `http://localhost:8000`. To test on a mobile device, you'll need to use your computer's local IP address.

4.  **Scan a QR code:**
    Point your device's camera at any QR code. You should see a yellow, rotating cube appear on top of the QR code in the camera feed.
