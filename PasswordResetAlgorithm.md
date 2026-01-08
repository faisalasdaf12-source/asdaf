Start
For each password reset request
    Receive user email
    If email exists in the system
        Generate reset token
        If new password meets security criteria
            Update password
            Display "Password reset successful"
        Else
            Display "Password does not meet security requirements"
    Else
        Display "User not found"
End For
End
