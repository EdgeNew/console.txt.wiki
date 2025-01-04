 if (message.replyTo) {
        // console.log("Thread ID:", message.replyTo.replyToTopId);
        // console.log("chat ID:", message?.chatId?.valueOf());
        // console.log("message text: ", message?.text)
        try {
            const originalMessage = await client.getMessages(message.peerId, {
                ids: message?.replyTo?.replyToMsgId
            });

            if (originalMessage.length > 0) {
                const threadMessage = originalMessage[0];
                //console.log("Original message text 
