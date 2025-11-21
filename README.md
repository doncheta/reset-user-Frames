# reset-user-Frames
function resetUserFrames() external override {
        delete userFavorites[msg.sender];
       }
