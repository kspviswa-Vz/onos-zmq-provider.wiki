_**### Note : Server is listening in port 7900**_

```
package com.test.viswa;

import org.zeromq.ZMQ;
import org.zeromq.ZMQ.Context;
import org.zeromq.ZMQ.Socket;

/**
 * Created by kspviswa-onos-mcord on 1/12/16.
 */
public class ZeromqClient {

    public static void main (String[] args) {

        // Prepare our context and subscriber
        Context context = ZMQ.context(1);

        Socket client = context.socket(ZMQ.REQ);
        //Socket client = context.socket(ZMQ.DEALER);
        client.setIdentity(args[0].getBytes());
        client.connect("tcp://localhost:7900");

        while (!Thread.currentThread ().isInterrupted ()) {
            client.send("Ready");
            System.out.println("Backlog " + client.getBacklog());
            System.out.println("HasrecieveMore " + client.hasReceiveMore());
            String content = client.recvStr();
            System.out.println("+++++++++++++++++++++++++++++++++++++++++++++++++++++");
            System.out.println("Content : " + content);
            System.out.println("+++++++++++++++++++++++++++++++++++++++++++++++++++++");
            System.out.println("");
        }
        context.term ();
    }
}

```