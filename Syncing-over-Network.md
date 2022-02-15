This project uses Photon PUN for network syncing.
- For syncing any Game object over the network it needs to have the `Photon View` Component on it.
- For grab interactables, along with `Photon View`, the `Photon Rigidbody View` and `XR Grab Network Interactable` components need to be added.

For syncing data from scripts over network you need to serialize the data fields to be sent over the network. First, add the script to a game object and add the `Photon View` component. The code should look something like this


```
using Photon.Pun;
using Photon.Realtime;

[RequireComponent(typeof(PhotonView))]
public class SampleClass: MonoBehaviour, IPunObservable
{
    [SerializeField]
    public float field1= 21;

    public float tempDelta;

    [SerializeField]
    public int field2;

    // Add all the other methods in
    .
    .
    .
    .
    .
    .
    // Remember to add this method at the end
    public void OnPhotonSerializeView(PhotonStream stream, PhotonMessageInfo info)
    {
        if (stream.IsWriting)
        {
            stream.SendNext(field1);
            stream.SendNext(field2);
        }
        else
        {
            field1= (float)stream.ReceiveNext();
            field2= (int)stream.ReceiveNext();
        }
    }
}

```