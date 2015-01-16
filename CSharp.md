* [Invoking code on UI thread](http://stackoverflow.com/questions/10170448/how-to-invoke-a-ui-method-from-another-thread) - `BeginInvoke(new MethodInvoker( () => /* business */ ))`

* Extension method for thread-safe UI calls:
<pre>
    public static class ThreadExtensions
    {
        // Courtesy of casperOne - http://stackoverflow.com/a/571727
        public static void SynchronizedInvoke( this ISynchronizeInvoke sync, Action action )
        {
            if ( !sync.InvokeRequired ) {
                action();
                return;
            }
            try {
                sync.Invoke( action, new object[] { } );
            }
            catch {
                // Eat exception; probably from a closed window.  Never eat exceptions.
                }
            }
        }
    }
</pre>