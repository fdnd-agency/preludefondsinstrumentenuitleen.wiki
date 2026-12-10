# Tests

## Lighthouse results

<img width="645" height="173" alt="image" src="https://github.com/user-attachments/assets/fc68201b-fbc5-4c92-8aa6-d95861d432cb" />


## Accessibility test

It uses the same atoms from other forms so the accessibility is still the same for the most part.

The new error message is in red to show its an error and is between the label and the input to show where its relevant and tells you exactly what's wrong. The only thing that can be improved is that it still shows that the input is valid by making the border green.

<img width="678" height="190" alt="image" src="https://github.com/user-attachments/assets/643e659c-8235-44db-8b29-344b7a12a0ac" />

### Accessibility improvement

Now when putting in a wrong name it will check if you changed it and make the border color red if you did not change it yet.

<img width="296" height="163" alt="image" src="https://github.com/user-attachments/assets/c93ab10c-a32c-4ef7-a3db-d048f59f50c5" />



## Responsive design test

It uses the same form styling as the other forms so its responsive and works well on both desktop and mobile.

Except for the new error message when trying to update the instrument name to an already existing name.

This is on 360px width.

<img width="451" height="177" alt="image" src="https://github.com/user-attachments/assets/e2367eed-3c10-4830-a58d-12f54d3c654a" />

### Text-wrap fix

The error message now wraps when its too long to display on 1 row. Fixed in [this commit](https://github.com/fdnd-agency/preludefondsinstrumentenuitleen/pull/118/commits/6822c454b19f03163876f757fd864f0c0f6e2ab4).

<img width="358" height="166" alt="image" src="https://github.com/user-attachments/assets/91fd22eb-e531-48a1-9901-63a1cb60d190" />



## Performance test

I did a lighthouse test to see if the performance on the page is good. It scored 95/100 so the performance is good.

<img width="536" height="629" alt="image" src="https://github.com/user-attachments/assets/94f56d76-8baf-4bd6-8528-02c55a36134e" />

<img width="699" height="304" alt="image" src="https://github.com/user-attachments/assets/2fd2e231-f052-4132-bae7-1def42d296dc" />




