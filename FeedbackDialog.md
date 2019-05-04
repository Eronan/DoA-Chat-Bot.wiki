The dialog for the user to provide Feedback. It details the conversation flow for when the bot is asking for feedback from the user.

# Prompts
| Prompt Type | Name |
|---------------|---------------|
| ConfirmPrompt | ConfirmPrompt |
| TextPrompt | TextPrompt |
| ChoicePrompt | ChoicePrompt |

# WaterfallDialog Steps
**Name:** WaterfallDialog
1. [ConfirmStepAsync](#ConfirmStepAsync)
2. [IssueStepAsync](#IssueStepAsync)
3. [RateStepAsync](#RateStepAsync)
4. [FinalStepAsync](#FinalStepAsync)

## ConfirmStepAsync
```
private async Task<DialogTurnResult> ConfirmStepAsync(WaterfallStepContext stepContext, CancellationToken cancellationToken)
{
    //Ask if the Bot has resolved the issue
    var msg = $"Did I manage to help you answer your question?";

    return await stepContext.PromptAsync(nameof(ConfirmPrompt), new PromptOptions { Prompt = MessageFactory.Text(msg) }, cancellationToken);
}
```
Asks if the bot has managed to solve the user's issue and provides the user with a ConfirmPrompt.

## IssueStepAsync
```
private async Task<DialogTurnResult> IssueStepAsync(WaterfallStepContext stepContext, CancellationToken cancellationToken)
{
    var feedbackDetails = (FeedbackDetails)stepContext.Options;

    //Save the result from ConfirmStepAsync
    feedbackDetails.Solved = (bool)stepContext.Result;

    if (!feedbackDetails.Solved)
    {
        //If Booking Detials is not solved ask what the issue was
        return await stepContext.PromptAsync(nameof(TextPrompt), new PromptOptions { Prompt = MessageFactory.Text("What was the issue with the response?") }, cancellationToken);
    }
    else
    {
        //Return empty string
        return await stepContext.NextAsync("");
    }
}
```
Stores the user's answer from [ConfirmStepAsync](#ConfirmStepAsync) into feedbackDetails.Solved. Then, if the question was not solved it asks the user for a complain by using a TextPrompt.


## RateStepAsync
```
private async Task<DialogTurnResult> RateStepAsync(WaterfallStepContext stepContext, CancellationToken cancellationToken)
{
    var feedbackDetails = (FeedbackDetails)stepContext.Options;

    //Save result from IssueStepAsync
    feedbackDetails.Issue = (string)stepContext.Result;

    //Ask if the Bot has resolved the issue
    var msg = $"Would you please rate how well I answered your question?";

    string[] RateChoices = new string[6] { "0", "1", "2", "3", "4", "5" };

    return await stepContext.PromptAsync(nameof(ChoicePrompt), new PromptOptions { Prompt = MessageFactory.Text(msg), Choices = ChoiceFactory.ToChoices(RateChoices) }, cancellationToken);
}
```
Stores the user's answer from [IssueStepAsync](#IssueStepAsync) into feedbackDetails.Issue. Then asks the user to rate the chatbot.

## FinalStepAsync
```
private async Task<DialogTurnResult> FinalStepAsync(WaterfallStepContext stepContext, CancellationToken cancellationToken)
{
    var feedbackDetails = (FeedbackDetails)stepContext.Options;
    feedbackDetails.Rating = stepContext.Index - 1;

    return await stepContext.EndDialogAsync(feedbackDetails);
}
```
Stores the user's answer from [RateStepAsync](#RateStepAsync) into feedbackDetails.Rating. Then ends the dialog returning back to the previous dialog.