On dealing with unsigned drivers with DPInst...
>DPInst has two "silencing" flags -- `/q` (Quiet) and `/sw` (Supress Wizard). /q implies Quiet but also probably (I didn't test!) sets `DI_QUIETINSTALL` when issuing the `DIF_REMOVE` request. Apparently this makes the SetupAPI library (of Windows XP) go "they're trying to go sneaky on me!" and reject the installation if the certificate isn't a treasured WHQL[*] one.

>Note that DPInst itself ignores the certificate's validity when the `/lm` (Legacy Mode) flag is set, but it's the underlying Windows that'll reject it still.

>The solution is to use the `/sw` flag (along with `/lm`).