import java.io.*;
import java.net.*;
import java.util.Scanner;

public class client {
    public static void main (String[]  args) throws Exception {
        Socket socket = new Socket("localhost", 5000);
        System.out.println("Connected to server.");


        BufferedReader in = new BufferedReader(new InputStreamReader(socket.getInputStream()));
        PrintWriter out = new PrintWriter(socket.getOutputStream(), true);

        Scanner input = new Scanner(System.in);


        Thread readerThread = new Thread(() -> {
            String msg;
            try {
                while ((msg = in.readLine()) != null) {
                    System.out.println("Server says: " + msg);
                    if (msg.equals("exist")) {
                        break;
                    }
                }
            } catch (IOException e) {
                System.out.println(e);
            }
        });
        readerThread.start();

        String message;
        while (true) {
            message = input.nextLine();
            out.println(message);
            if (message.equals("exist")) {
                System.out.println("You ended the chat.");
                break;
            }
        }

        socket.close();
        input.close();
    }
}





import java.io.*;
import java.net.*;
import java.util.Scanner;

public class Server {
    public static void main(String[] args) throws Exception {
        ServerSocket serverSocket = new ServerSocket(5000);
        System.out.println("Server started, listening on port 5000...");

        Socket socket = serverSocket.accept();
        System.out.println("A client has connected.");

        BufferedReader in = new BufferedReader(new InputStreamReader(socket.getInputStream()));
        PrintWriter out = new PrintWriter(socket.getOutputStream(), true);

        Thread readerThread = new Thread(() -> {
            String msg;
            try {
                while ((msg = in.readLine()) != null) {
                    System.out.println("Client says: " + msg);
                    if (msg.equals("exist")) {
                        System.out.println("The client ended the chat.");
                        break;
                    }
                }
            } catch (IOException e) {
                System.out.println(e);
            }
        });
        readerThread.start();

        Scanner input = new Scanner(System.in);
        String message;
        while (true) {
            message = input.nextLine();
            out.println(message);
            if (message.equals("exist")) {
                System.out.println("You ended the chat.");
                break;
            }
        }

        serverSocket.close();
        socket.close();
        input.close();
    }
}
