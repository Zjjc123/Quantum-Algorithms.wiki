Algorithm to teleport a qubit to an infinite distance away by sending two classical bits.

Teleportation is needed because transporting qubit isn't always a viable option due to it's volatile nature. 

The algorithm works by A entangling two qubits at the beginning and send them to B. A then tangles the qubit that it wants to send with the qubit it has. Then two classical messages are sent to B and the qubit is recovered. 

Starting with
![](https://imgur.com/nXIWw0I)

The current algebraic tripartite state (tensor product of a qubit and the bell state 00)
![](https://imgur.com/cKQsnnz)

Since (it can be proven that)
![](https://imgur.com/BrprIc4)

We basically are able to convert the tripartite state into a tensor product of the bell state of the qubit A has with the qubit A wants to send --> and the information of the C qubit (the one being sent) in B.

Then by applying the adjoint of Bell to turn the tripartite state into a tensor product of basis state in the z-axis and the information of the C qubit in B. 
![](https://imgur.com/Iy02gyZ)

Then by applying a local unary operator to the B-register we can return the qubit into the original C qubit
![](https://imgur.com/6r57v9h)

The circuit would look like
![](https://imgur.com/kYgx1kp)

since ![](https://imgur.com/dqd1hXG)
Circuit becomes 
![](https://imgur.com/Bk72gtU)

Adding the bell state part gives us the final circuit
![](https://imgur.com/aG1Q5cC)
