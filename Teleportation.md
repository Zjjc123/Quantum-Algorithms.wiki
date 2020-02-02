Algorithm to teleport a qubit to an infinite distance away by sending two classical bits.

Teleportation is needed because transporting qubit isn't always a viable option due to it's volatile nature. 

The algorithm works by A entangling two qubits at the beginning and send them to B. A then tangles the qubit that it wants to send with the qubit it has. Then two classical messages are sent to B and the qubit is recovered. 

Starting with
![](https://i.imgur.com/nXIWw0I.png)

The current algebraic tripartite state (tensor product of a qubit and the bell state 00)
![](https://i.imgur.com/cKQsnnz.png)

Since (it can be proven that)
![](https://i.imgur.com/BrprIc4.png)

We basically are able to convert the tripartite state into a tensor product of the bell state of the qubit A has with the qubit A wants to send --> and the information of the C qubit (the one being sent) in B.

Then by applying the adjoint of Bell to turn the tripartite state into a tensor product of basis state in the z-axis and the information of the C qubit in B. 
![](https://i.imgur.com/Iy02gyZ.png)

Then by applying a local unary operator to the B-register we can return the qubit into the original C qubit
![](https://i.imgur.com/6r57v9h.png)

The circuit would look like
![](https://i.imgur.com/kYgx1kp.png)

since ![](https://i.imgur.com/dqd1hXG.png)
Circuit becomes 
![](https://i.imgur.com/Bk72gtU.png)

Adding the bell state part gives us the final circuit
![](https://i.imgur.com/aG1Q5cC.png)
